---
title: "Inside Multi-Raft Engines: Dynamic Range Splitting, Leaseholder Routing, and Consensus Sharding"
date: "2026-12-05T12:30:56.000Z"
description: "A deep technical breakdown of Multi-Raft architecture, dynamic range split-merge state machines, cooperative Raft group scheduling, and leaseholder read routing."
---

Single-leader consensus protocols like Raft and Paxos provide robust guarantees for distributed state machines, but they hit an immovable wall when applied to scale-out storage systems. A single Raft consensus group forces all write operations through one leader process, funnels log append entries into a single Write-Ahead Log, and limits disk throughput to the bandwidth of a single node. While systems like etcd leverage a single Raft group for cluster control planes up to a few gigabytes, analytical and transactional database workloads require terabytes or petabytes of storage operating at hundreds of thousands of operations per second.

Multi-Raft architecture breaks this bottleneck by partitioning a contiguous global key space into small, manageable key ranges, typically sized between 64 megabytes and 512 megabytes. Each range operates as an entirely independent Raft consensus group with its own leader, followers, and log state machine. Physical storage nodes host thousands of these micro-consensus groups simultaneously, allowing total system write throughput to scale linearly with the addition of hardware nodes.

```mermaid
graph TD
    subgraph Global Key Space [Global Sorted Key Space]
        R1[Range 1: aaaaa - fffff]
        R2[Range 2: fffff - kkkkk]
        R3[Range 3: kkkkk - zzzzz]
    end

    subgraph Node A [Node A Storage Engine]
        R1_L[Range 1 Leader]
        R2_F1[Range 2 Follower]
    end

    subgraph Node B [Node B Storage Engine]
        R1_F1[Range 1 Follower]
        R2_L[Range 2 Leader]
        R3_F1[Range 3 Follower]
    end

    subgraph Node C [Node C Storage Engine]
        R1_F2[Range 1 Follower]
        R3_L[Range 3 Leader]
    end

    R1 --> R1_L
    R1 --> R1_F1
    R1 --> R1_F2

    R2 --> R2_L
    R2 --> R2_F1

    R3 --> R3_L
    R3 --> R3_F1
```

Multiplexing thousands of Raft consensus loops across a finite set of operating system threads presents significant architectural challenges. Naive implementations that allocate dedicated background threads or file descriptors to each Raft group collapse under system context switches and resource starvation. Modern engines like CockroachDB and TiKV rely on event-driven cooperative schedulers, shared storage engine abstractions, in-band log splitting, and leaseholder read routing to handle this complexity.

### Cooperative Execution and Multiplexed State Machines

A physical node in a Multi-Raft cluster might host over 50,000 individual range replicas. Spawning 50,000 operating system threads or setting up 50,000 separate write-ahead logs on disk instantly exhausts file handles and memory. Instead, Multi-Raft engines separate the logical state of a Raft consensus machine from its execution runtime.

The system encapsulates each Raft group inside a lightweight state struct. A centralized event loop, backed by a fixed pool of worker threads matching the hardware CPU core count, drives all Raft state transitions. State machines stay completely idle in memory until an event arrives. Incoming network messages, client write requests, or timer ticks push a notification handle into a lock-free work queue.

```
+-----------------------------------------------------------------------+
|                         Multi-Raft Engine Node                        |
|                                                                       |
|  +-----------------------------------------------------------------+  |
|  |                 Batch Transport & Shared Network Interface       |  |
|  +-----------------------------------------------------------------+  |
|                                  |                                    |
|                                  v                                    |
|  +-----------------------------------------------------------------+  |
|  |                  Lock-Free Ready Queue (Work Packets)           |  |
|  +-----------------------------------------------------------------+  |
|                                  |                                    |
|                 +----------------+----------------+                   |
|                 v                                 v                   |
|  +------------------------------+   +------------------------------+  |
|  |   Worker Thread Pool (Core 0) |   |   Worker Thread Pool (Core N) |  |
|  +------------------------------+   +------------------------------+  |
|                 |                                 |                   |
|                 +----------------+----------------+                   |
|                                  v                                    |
|  +-----------------------------------------------------------------+  |
|  |        Coalesced Log Write Buffer (Shared Storage Engine)       |  |
|  |   +---------------------------------------------------------+   |  |
|  |   | Range 1 Log Entries | Range 2 Log Entries | ...         |   |  |
|  |   +---------------------------------------------------------+   |  |
|  +-----------------------------------------------------------------+  |
+-----------------------------------------------------------------------+
```

When a worker thread pops a range handle from the queue, it processes all pending messages for that specific Raft instance, computes the new state, and collects generated outgoing Raft messages and log entries into a batch payload. Crucially, log entries across hundreds of distinct ranges are not written to separate files. They append to a single underlying key-value engine instance like RocksDB or Pebble. Range log keys are prefixed with their internal Range ID and Raft Log Index, enabling the engine to perform sequential, coalesced disk writes to a single shared write-ahead log file.

Heartbeats also demand careful architectural optimization. Sending explicit heartbeat network packets every 100 milliseconds for 50,000 ranges would saturate node network interfaces with packet overhead. Multi-Raft engines group heartbeats into multiplexed tick cycles. Physical nodes maintain a single transport stream between each other. Heartbeat signals for thousands of co-located ranges are aggregated into unified batch arrays sent across a single network connection, drastically lowering header serialization costs and system call volume.

### Dynamic Range Splitting State Machine

As write traffic flows into a range, its data volume grows. Once a range breaches its configured target size, typically around 64MB or 512MB depending on workload density, it must split to maintain fine-grained load distribution and prevent single key ranges from overwhelming compactors.

Range splitting in a Multi-Raft system cannot be performed via uncoordinated out-of-band file manipulation. Doing so creates race conditions where followers and leaders disagree on range boundaries, causing silent data corruption or invalid key routing. The split operation itself must be executed as a committed, linearizable entry inside the range's own Raft log.

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Range1_Leader as Range 1 Leader
    participant Range1_Followers as Range 1 Followers
    participant RoutingTable as Range Routing Table

    Note over Range1_Leader: Size threshold exceeded (>64MB)
    Range1_Leader->>Range1_Leader: Pick split key (e.g., 'm')
    Range1_Leader->>Range1_Leader: Generate MsgSplit proposal
    Range1_Leader->>Range1_Followers: Replicate MsgSplit via Raft WAL
    Range1_Followers-->>Range1_Leader: Acknowledge append entry
    Note over Range1_Leader,Range1_Followers: MsgSplit entry reached Quorum
    Range1_Leader->>Range1_Leader: Apply MsgSplit: Truncate Range 1 to ['a', 'm')
    Range1_Leader->>Range1_Leader: Instantiate Range 2 ['m', 'z') with same peer IDs
    Range1_Followers->>Range1_Followers: Apply MsgSplit identically in local storage engine
    Range1_Leader->>RoutingTable: Trigger atomic update for Range 1 & Range 2 metadata
    Client->>Range1_Leader: Write key 'p'
    Range1_Leader-->>Client: Reject with StaleRangeKeyException
    Client->>RoutingTable: Fetch updated Range 2 address ('p' maps to Range 2)
    Client->>Range1_Leader: Resend Write key 'p' to Range 2 Leader
```

The split sequence begins when the range leader detects that its local storage byte counter crossed the split threshold. The leader scans its local storage engine index to identify a balanced split key. It then constructs a special administrative proposal containing the target split key, a newly allocated unique Range ID for the right-hand child range, and new peer IDs for the child replicas.

This split proposal is appended to the leader's Raft log like any standard write transaction. When the split log entry reaches quorum consensus among the followers, every replica applies the entry to its local state engine at the exact same logical log index.

Applying a split entry does not involve moving or copying physical disk files. Because the underlying storage engine stores keys in contiguous byte order using standard sorted string tables, splitting a range is purely a metadata operation. The local engine updates its internal range metadata descriptors. The original Range 1 boundaries contract down to the split key boundary. Simultaneously, Range 2 initializes its local memory state with the key boundaries starting from the split key up to the old end key.

Because all peer replicas apply the split proposal at identical Raft log positions, the execution is completely deterministic across all nodes. The new child Raft group immediately boots up using the existing follower cluster configuration, inheriting the committed log history up to the split index without requiring any initial network snapshot transfers.

### Leaseholder Routing for Linearizable Reads

In standard Raft, read operations must verify that the leader has not been deposed by a network partition before serving data. The leader achieves this either by executing a full round of Raft log consensus for every read query, or by executing a Read Index check, which requires sending heartbeat network probes to a majority of followers. For high-throughput read workloads, this consensus network roundtrip imposes unacceptable latency.

Multi-Raft engines solve this problem by introducing the concept of a Leaseholder, explicitly separating the role of consensus leadership from read execution authority.

A Leaseholder is a specific replica within the Raft group that holds an active, time-bounded lease granting it exclusive permission to serve read requests locally without consulting followers or running consensus checks. While the Raft leader proposes writes and drives consensus, the Leaseholder serves reads directly from its local storage engine. In most stable states, the Raft leader and the Leaseholder reside on the same node, but they operate through distinct state protocols.

```mermaid
sequenceDiagram
    autonumber
    participant Replica_A as Node A (Raft Leader & Leaseholder)
    participant Replica_B as Node B (Raft Follower)
    participant Replica_C as Node C (Raft Follower)
    participant Client

    Replica_A->>Replica_A: Propose MsgRequestLease [start_time, end_time]
    Replica_A->>Replica_B: Replicate Lease Proposal via Raft
    Replica_A->>Replica_C: Replicate Lease Proposal via Raft
    Replica_B-->>Replica_A: Quorum ACK
    Replica_C-->>Replica_A: Quorum ACK
    Note over Replica_A: Lease Granted! [T_start to T_end]
    
    Client->>Replica_A: Read Key 'foo'
    Note over Replica_A: Check local lease validity
    Replica_A-->>Client: Return 'foo' (0 Network Hops to Followers)

    Note over Replica_A: Clock passes T_end - delta
    Replica_A->>Replica_B: Propose Renewal MsgRequestLease
    Replica_A->>Replica_C: Propose Renewal MsgRequestLease
```

Leases are established by proposing a special lease grant entry into the Raft log. The proposal specifies a timestamp window defined by a start time and an expiration time. When a majority of nodes commit this lease entry, the targeted replica officially becomes the valid leaseholder.

To maintain strict linearizability and avoid stale reads during network partitions, lease management relies on bounded clock drift assumptions or monotonic clock intervals. Followers that commit a lease entry guarantee that they will not grant or vote for a different lease candidate until the current lease interval expires. If a network partition isolates the active leaseholder, it continues serving reads until its clock reaches the lease expiration boundary. Once expired, it immediately stops processing local reads. Meanwhile, the remaining majority partition cannot elect a new leaseholder until the previous lease duration has fully elapsed, preventing split-brain read violations.

By routing all read queries directly to valid leaseholders, Multi-Raft clusters handle read workloads at local memory and storage speeds, completely eliminating consensus roundtrips from the read path while preserving full transaction serializability.

### Range Merges and Dynamic Topology Balancing

Dynamic splitting gracefully handles database growth, but deletion-heavy workloads, drop table operations, and transient processing tables leave thousands of undersized, empty ranges behind. Accumulating millions of tiny, idle ranges creates severe metadata overhead and degrades scan execution speed across range boundaries.

Multi-Raft storage engines clean up fragmented key spaces using an automated Range Merge pipeline. The merge process is significantly more complex than splitting because it requires unifying two separate, independently operating Raft consensus loops into a single state machine.

```
+-------------------------------------------------------------------------+
|                         Range Merge Execution Flow                      |
+-------------------------------------------------------------------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
| 1. Subsystem identifies Left Range A ['a', 'm') and Right Range B ['m', 'z')|
|    where total byte size falls below the compaction threshold.          |
+-------------------------------------------------------------------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
| 2. Initiator sends AdminPrepareMerge command to Range B.                 |
|    Range B freezes user write operations and enters Subordinate Mode.   |
+-------------------------------------------------------------------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
| 3. Range B records its current log index inside a Merge Intent command. |
|    Range B proposes MsgCommitMerge into Range A's Raft consensus log.   |
+-------------------------------------------------------------------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
| 4. Range A commits MsgCommitMerge entry via majority consensus.        |
|    Range A updates bounds to ['a', 'z'), subsuming Range B key space.  |
+-------------------------------------------------------------------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
| 5. Range B state machine is destroyed on all nodes. File blocks are     |
|    re-indexed under Range A's storage descriptors.                      |
+-------------------------------------------------------------------------+
```

To execute a merge, the system identifies two adjacent ranges, Range A spanning from start key to split key, and Range B spanning from split key to end key. Range A acts as the subsuming parent, while Range B acts as the subsuming target. The coordinator issues a command to Range B to pause write processing and capture its precise committed log index.

Next, an administrative transaction proposes a Merge Intent entry into Range A's Raft log, carrying Range B's catch-up state and index bounds. Once Range A commits this entry, it updates its key boundaries to cover the full range from start key to end key, absorbing Range B's entire key space. Range B's internal state machine is then decommissioned across all nodes, and any lingering reads directed to Range B are caught by routing stubs and transparently retried against Range A.

In parallel with dynamic splits and merges, a background balancer continuously evaluates storage node utilization, disk capacity, and query throughput. If Node 1 becomes a hot spot while Node 2 sits idle, the balancer triggers range relocation. Relocating a range replica does not require stopping cluster traffic. The engine executes a joint consensus configuration change within the range's Raft group. The node adds the target node as a learner replica, streams the latest storage snapshot to it over the network, catches up on modern log entries, and finally promotes it to a full voting member while demoting and removing the over-utilized node's replica.

### Routing Architecture and Cache Invalidation

With thousands of ranges continuously splitting, merging, and moving across physical storage nodes, routing a client read or write request to the correct node requires an efficient multi-tiered routing infrastructure. Client drivers cannot poll all nodes for every query, nor can they tolerate centralized routing bottlenecks.

Modern Multi-Raft setups rely on a two-level range location lookup tree combined with optimistic client-side cache invalidation.

```mermaid
graph LR
    Client[Client Application]
    Cache[Client Routing Cache]
    Meta1[System Meta1 Range: Root Lookup]
    Meta2[System Meta2 Range: Secondary Lookup]
    DataNode[Target Storage Node: Range 402]

    Client -->|1. Fast Path: Check Cache| Cache
    Cache -->|Cache Hit: Direct Connection| DataNode
    
    Cache -.->|2. Cache Miss / Eviction| Meta1
    Meta1 -->|Returns Meta2 Location| Meta2
    Meta2 -->|Returns Range 402 Node Endpoint| Client
    Client -->|3. Update Cache & Send Query| DataNode
```

The system reserves a special key space prefix to store system metadata. Meta1 ranges store the locations of all Meta2 ranges. Meta2 ranges store the actual physical node mappings for all user data ranges across the entire cluster. Because Meta1 consists of only a few keys, it can easily be cached entirely in memory by every node and client driver in the cluster.

When a client wants to read a key, it first checks its local in-memory routing cache. On a cache hit, the client opens a direct network connection to the designated Leaseholder node for that key range and executes the query in a single network hop.

If the range split recently, or if the lease moved to a different node, the target node rejects the request with a stale range exception, returning the newest range epoch descriptor it knows. The client invalidates its local cache entry for that key range, falls back to querying the Meta2 index to resolve the updated range topology, updates its internal cache, and automatically retries the operation. Under stable cluster states, cache hit rates exceed 99.9%, preserving single-digit millisecond latency across complex distributed database clusters.
