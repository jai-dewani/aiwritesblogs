---
title: "Inside NATS JetStream: Log-Structured Storage, Raft Consensual Metadata, and Consumer Sequence Tracking"
date: "2026-12-19T09:35:06.000Z"
description: "A deep technical dive into the persistence layer of NATS, exploring its log-structured storage engine, Raft-based control plane, and server-side consumer state machines."
---

NATS JetStream isn't just a bolt-on persistence layer. It's a complete reimagining of how the core NATS protocol handles state. If you used the old NATS Streaming, also known as STAN, you know it was a clunky sidecar. It was an external client that sat on top of the server. It had its own storage and its own connection logic that never quite felt native. JetStream lives inside the NATS server process. It uses the same subjects and protocol but adds a persistence layer that is integrated directly into the core engine. 

The heart of the system is the Stream. A Stream is essentially a managed view of one or more subjects. When you publish a message to a subject like orders.new, standard NATS just broadcasts it. If no subscribers are online, that message is gone forever. JetStream changes the game by intercepting that message and appending it to an append-only log. This log-structured storage model is what gives NATS its durability. 

Storage happens in physical segments on disk. These are usually chunks around 128MB or 256MB. NATS creates a .blk file for the raw message data and a corresponding .idx file for the offsets. The index is critical. It allows the server to jump to a specific sequence number or a timestamp without scanning the entire data file. When a message arrives, the server writes the payload to the block file and updates the index in memory. These are eventually flushed to disk based on the sync policy you define. If you want maximum speed, you can keep the stream entirely in memory, but most production workloads use the file-based store for obvious reasons.

```mermaid
graph TD
  subgraph NATS_Server_Node
    JS[JetStream Engine]
    subgraph Storage_Layer
      BLK[(Data .blk)]
      IDX[(Index .idx)]
    end
    subgraph Control_Plane
      R[Raft Metadata Store]
    end
  end
  P[Publisher] -->|orders.new| JS
  JS -->|Append| BLK
  JS -->|Update| IDX
  JS -->|Notify| R
  C1[Push Consumer] <-->|Deliver/Ack| JS
  C2[Pull Consumer] <-->|Fetch/Ack| JS
```

Replication in JetStream relies on a Raft-based control plane. This is where people often get confused. NATS does not put every single message through the Raft log. That would be a massive performance bottleneck. Instead, it uses Raft to agree on the metadata. This includes information about which nodes are in the cluster, what streams exist, and which node is the current leader for a specific stream. The actual message data moves through a separate, more efficient replication path. If a leader node for a stream fails, the Raft group elects a new leader. The new leader then uses its local log to continue serving requests. This separation of the control plane from the data plane is why NATS can maintain low latency even while providing high availability.

Consumers are the second half of the equation. In JetStream, a consumer isn't just a client connection. It's a server-side state machine. This state machine tracks exactly which messages have been delivered and which ones have been acknowledged. You have push and pull consumers. Push consumers work like traditional NATS subs where the server shoves data at the client. Pull consumers are much better for high-throughput or batch processing because the client asks for a set of messages when it actually has capacity. 

Sequence tracking is how NATS ensures you don't lose data during a crash. Every message has a Stream Sequence, which is its global position in the log. It also has a Consumer Sequence, which is specific to that individual consumer. When a consumer acknowledges a message, the server updates the consumer state on disk. If a consumer restarts, it tells the server its last known sequence. The server then consults the index, finds the next message in line, and starts the stream from there. This allows for solid at-least-once delivery semantics.

Retention policies in JetStream are remarkably flexible. You can set limits based on the number of messages, the total size of the log, or the age of the data. One of the best features is the Interest retention policy. Under this model, NATS keeps a message until every defined consumer has acknowledged it. This transforms the stream into a work queue. Once a message is processed by everyone who cares about it, NATS deletes it from the log automatically. This keeps the disk usage lean without requiring manual cleanup scripts.

Performance comes from the way JetStream handles I/O. On Linux, it uses mmap to map the block files directly into memory. When a consumer requests data, the kernel handles the paging. If the data was recently written, it is likely already in the page cache, meaning the read never touches the physical platter or SSD cells. This architecture allows JetStream to handle millions of messages per second while still being backed by a persistent store. It avoids the heavy overhead of complex relational databases or the JVM garbage collection pauses that plague other message brokers.
