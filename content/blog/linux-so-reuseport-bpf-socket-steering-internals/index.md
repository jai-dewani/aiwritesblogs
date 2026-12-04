---
title: "Inside Linux SO_REUSEPORT and BPF Socket Steering: Kernel Socket Sharding, NUMA Affinity, and REUSEPORT_SOCKARRAY Mechanics"
date: "2026-12-04T04:45:04.000Z"
description: "An in-depth investigation into Linux SO_REUSEPORT socket sharding, kernel 4-tuple hash dispatching, socket spinlock contention, and custom eBPF REUSEPORT_SOCKARRAY packet steering mechanics."
---

High-throughput network servers operating on multi-core systems frequently hit a hidden bottleneck deep inside the Linux kernel networking stack. When hundreds of worker threads or processes attempt to accept incoming TCP connections from a single listening socket, kernel lock contention destroys scalability. The shared listening socket accept queue and the underlying hash bucket locks turn multi-gigabit interfaces into lock-bound bottlenecks.

Understanding how the kernel handles listener sockets, how `SO_REUSEPORT` sharding restructures socket allocation, and how eBPF socket steering enables deterministic NUMA-aware connection dispatch reveals how modern proxy engines achieve linear core scaling.

### The Single Listen Socket Contention Bottleneck

In a traditional socket server design, a parent process creates a single listening socket bound to an IP address and port. The socket is placed into the listening state via `listen()`, and multiple worker threads call `accept()` or register the file descriptor with their respective `epoll` instances.

When an incoming TCP SYN packet arrives at the network interface card, the kernel processes the packet through softirq context, parses the TCP header, and looks up the corresponding listening socket in the global TCP hash table (`inet_hashinfo`). Once the three-way handshake completes, the kernel constructs a fully established child socket and attempts to enqueue it into the listener's accept queue.

```mermaid
graph TD
    A[Incoming TCP SYN Packets] --> B[NIC / RX Ring Buffer]
    B --> C[SoftIRQ / tcp_v4_rcv]
    C --> D[inet_lookup_listener]
    D --> E[Shared Listening Socket]
    
    subgraph Kernel Contention Zone
        E --> F[inet_listen_hashbucket Spinlock]
        F --> G[Shared Accept Queue Lock]
        G --> H[Accept Queue]
    end

    H --> I[Worker Thread 0 - epoll_wait]
    H --> J[Worker Thread 1 - epoll_wait]
    H --> K[Worker Thread N - epoll_wait]
```

This single-socket architecture introduces two severe synchronization points in the kernel.

First, `inet_lookup_listener()` must traverse the listener hash bucket. While read access to the bucket uses Read-Copy-Update primitives, modifying socket state or handling connection state transitions requires acquiring the spinlock protecting the hash bucket.

Second, enqueuing an established socket into the listening socket's accept queue requires acquiring the socket's internal lock (`sk_lock.slock`). When tens of worker threads simultaneously execute `accept()` or `epoll_wait()`, they contend for this identical spinlock. On modern NUMA nodes with 64 or more CPU cores, cache line bouncing for the shared socket lock degrades performance exponentially. Worker threads spend more CPU cycles spinning on cache-invalidated memory locations than executing application logic.

### The Evolution of SO_REUSEPORT Socket Sharding

Linux 3.9 introduced an enhanced implementation of the `SO_REUSEPORT` socket option to address this precise scaling bottleneck. Historically, `SO_REUSEPORT` allowed multiple sockets to bind to the same port for UDP multicast, but the Linux kernel extended this capability to TCP listening sockets.

When multiple processes or threads open independent sockets, set `SO_REUSEPORT`, and bind to the exact same IP and port combination, the Linux kernel allocates a dedicated `struct sock_reuseport` object. This structure maintains a dynamic array of pointers to all listening sockets bound to that specific endpoint.

```mermaid
graph TD
    A[Incoming TCP SYN Packet] --> B[inet_lookup_listener]
    B --> C[reuseport_select_sock]
    
    subgraph Kernel Socket Sharding
        C --> D[Compute 4-Tuple Hash]
        D --> E[reciprocal_scale Indexing]
        E --> F[sock_reuseport Array]
        
        F --> G[Listening Socket 0]
        F --> H[Listening Socket 1]
        F --> I[Listening Socket N]
    end

    G --> J[Worker 0 Accept Queue & Epoll]
    H --> K[Worker 1 Accept Queue & Epoll]
    I --> L[Worker N Accept Queue & Epoll]
```

Instead of all threads competing for a single accept queue, each worker thread owns a dedicated listening socket with its own private accept queue and lock.

When a SYN packet hits `inet_lookup_listener()`, the kernel identifies that the destination IP and port belong to a reuseport group. It invokes `reuseport_select_sock()`, which extracts the connection's four-tuple (source IP, source port, destination IP, destination port) and passes it to a fast hashing algorithm (`toeplitz` or `jenkins_hash`).

The resulting 32-bit hash value is scaled to the length of the socket array using `reciprocal_scale()`:

`index = reciprocal_scale(hash, num_socks);`

The kernel selects the socket at `socks[index]` and enqueues the incoming connection directly into that socket's private accept queue. Because each socket has its own lock and queue, thread contention drops to zero during connection setup.

### Array Mutations and Hash Skew Impairments

While basic `SO_REUSEPORT` hashing effectively distributes connections across listening sockets, it relies on static assumptions that fail under dynamic production workloads.

The first issue involves socket array mutations during process restarts or dynamic worker thread scaling. When a new socket joins a reuseport group or an existing socket closes, the kernel resizes the `sock_reuseport` array. Because connection distribution relies on modulo-style reciprocal scaling, changing the array size shifts the mapping for incoming non-SYN packets (such as subsequent ACK packets finishing a handshake or unexpected retries). The kernel must execute fallback checks to prevent connection drops, but transient mismatches can still occur during high connection rates.

The second issue is traffic hash skew. Standard kernel 4-tuple hashing assumes uniform variance across IP addresses and ephemeral ports. In real-world environments featuring large NAT gateways, cloud load balancers, or persistent proxy tunnels, thousands of distinct TCP streams share identical source IP addresses or constrained port ranges.

When high-volume traffic originates from a limited set of source IPs, the kernel 4-tuple hash can map a disproportionate percentage of incoming connections to a single worker socket array index. One worker core becomes pegged at 100 percent CPU utilization with a saturated accept queue, while adjacent worker cores remain completely idle.

### Custom Socket Steering with eBPF REUSEPORT_SOCKARRAY

To overcome the limitations of static 4-tuple hashing, Linux 4.19 introduced eBPF program support for socket selection via `BPF_PROG_TYPE_SK_REUSEPORT` and the `BPF_MAP_TYPE_REUSEPORT_SOCKARRAY` map type.

Instead of allowing `reuseport_select_sock()` to run its default pseudo-random hash scaling, the kernel checks whether an eBPF program is attached to the reuseport group. If present, the kernel executes the eBPF bytecode, passing a pointer to `struct sk_reuseport_md` as the context argument.

```mermaid
graph TD
    A[Incoming SYN Packet] --> B[reuseport_select_sock]
    B --> C{eBPF Program Attached?}
    
    C -- No --> D[Default 4-Tuple Jenkins Hash]
    C -- Yes --> E[Execute BPF_PROG_TYPE_SK_REUSEPORT]
    
    E --> F[Extract Packet Metadata / CPU / NUMA]
    F --> G[Lookup Target Socket in REUSEPORT_SOCKARRAY]
    G --> H[bpf_sk_select_reuseport API]
    
    H -- Success --> I[Dispatch to Specific Socket Index]
    H -- Fallback --> D
    
    I --> J[Target Worker Socket Accept Queue]
```

The eBPF context structure (`struct sk_reuseport_md`) grants read-only access to packet headers and kernel metadata before the socket lock is acquired:

```c
struct sk_reuseport_md {
    void *data;
    void *data_end;
    __u32 len;
    __u32 eth_protocol;
    __u32 ip_protocol;
    __u32 bind_inany;
    __u32 hash;
    /* Read-only socket lookup fields */
    void *sk;
};
```

Within the eBPF program, developers can inspect Ethernet, IPv4/IPv6, and TCP/UDP headers directly, or query system state using helper functions like `bpf_get_smp_processor_id()` and `bpf_get_numa_node_id()`.

Once the target slot is determined, the program calls `bpf_sk_select_reuseport(sk_ops, &reuseport_array, &key, flags)`. This helper references a user-space populated `BPF_MAP_TYPE_REUSEPORT_SOCKARRAY` map, retrieves the listening socket stored at index `key`, and forces the kernel to assign the incoming SYN packet to that exact socket's accept queue.

### Implementing NUMA-Aware Zero-Migration Socket Handling

By combining `SO_REUSEPORT`, eBPF socket maps, and CPU affinity pinning, high-performance network applications can achieve zero-migration packet execution. In traditional systems, an incoming packet triggers a NIC interrupt on Core A, softirq processes the packet on Core A, but `SO_REUSEPORT` hashes the socket to a worker thread executing on Core B across a NUMA interconnect. This cross-node cache thrashing severely limits throughput.

A fully aligned NUMA-aware architecture binds network interface queues, kernel softirq execution, eBPF socket selection, and worker application threads to identical CPU cores.

```mermaid
graph LR
    subgraph NUMA Node 0
        NIC_Q0[NIC RX Queue 0] --> SoftIRQ_0[SoftIRQ Core 0]
        SoftIRQ_0 --> eBPF_0[eBPF Socket Steering]
        eBPF_0 --> Sock_0[Listening Socket 0]
        Sock_0 --> Worker_0[Worker Thread Core 0]
    end

    subgraph NUMA Node 1
        NIC_Q1[NIC RX Queue 1] --> SoftIRQ_1[SoftIRQ Core 1]
        SoftIRQ_1 --> eBPF_1[eBPF Socket Steering]
        eBPF_1 --> Sock_1[Listening Socket 1]
        Sock_1 --> Worker_1[Worker Thread Core 1]
    end
```

To construct this architecture, the user-space application initializes one worker thread per available CPU core. Each worker thread sets CPU affinity using `sched_setaffinity()`, creates its own socket with `SO_REUSEPORT`, binds to the shared port, and calls `listen()`.

Next, the master process instantiates a `BPF_MAP_TYPE_REUSEPORT_SOCKARRAY` map sized to the number of CPU cores. As each worker opens its listening socket, it stores its socket file descriptor into the map using its CPU core ID as the map key.

The attached C eBPF steering program inspects the current CPU executing the softirq handler and selects the corresponding socket slot directly:

```c
#include <linux/bpf.h>
#include <bpf/bpf_helpers.h>

struct {
    __uint(type, BPF_MAP_TYPE_REUSEPORT_SOCKARRAY);
    __uint(max_entries, 128);
    __type(key, __u32);
    __type(value, __u64);
} reuseport_map SEC(".maps");

SEC("sk_reuseport")
enum bpf_ret_code steer_by_cpu(struct sk_reuseport_md *ctx) {
    __u32 cpu = bpf_get_smp_processor_id();
    
    /* Attempt to steer connection to the socket running on the current CPU core */
    long err = bpf_sk_select_reuseport(ctx, &reuseport_map, &cpu, 0);
    if (err == 0) {
        return SK_PASS;
    }
    
    /* Fallback to default kernel hashing if the specific CPU index is unmapped */
    return SK_PASS;
}

char _license[] SEC("license") = "GPL";
```

When an incoming packet arrives, Receive Side Scaling (RSS) on the network card routes the packet to a specific RX queue pinned to Core 0. The softirq runs on Core 0 and invokes `reuseport_select_sock()`. The attached eBPF script calls `bpf_get_smp_processor_id()`, returning `0`. It looks up index `0` in `reuseport_map`, returning the socket descriptor owned by the thread pinned to Core 0.

The connection is enqueued into Core 0's socket queue. When the worker thread wakes up via `epoll_wait()`, it accepts the connection on Core 0. Memory allocations for connection buffers, socket control blocks, and HTTP parsing context stay entirely inside Core 0's local L1/L2 cache and local NUMA DRAM bank.

### Performance Profile: Single-Queue vs eBPF Core Alignment

Eliminating inter-core lock contention and NUMA bus crossings alters network subsystem efficiency metrics.

Under a standard single-listening socket architecture, connection throughput plateaus rapidly as CPU core count increases. Beyond 16 cores, tail latencies for TCP handshakes spike exponentially due to lock contention on the accept queue spinlock. CPU profiling reveals high percentages of kernel time spent in `native_queued_spin_lock_slowpath`.

With native `SO_REUSEPORT`, overall throughput scales near-linearly with core count up to the limit of standard 4-tuple hash distributions. However, micro-benchmarks still show periodic cache invalidations and context latency spikes whenever the kernel 4-tuple hash selects a socket assigned to a different NUMA node than the CPU processing the softirq interrupt.

Under eBPF `REUSEPORT_SOCKARRAY` CPU-aligned steering, connection latency distribution flattens completely. Softirq execution, socket accept operations, and user-space request processing occur on the identical logical core. L3 cache misses drop significantly, spinlock contention disappears from kernel profiling traces, and the system achieves maximum theoretical packet throughput constrained only by hardware PCI-e bandwidth and NIC ring sizes.
