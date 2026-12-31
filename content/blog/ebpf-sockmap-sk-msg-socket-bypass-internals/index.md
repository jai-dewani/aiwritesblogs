---
title: "Inside eBPF Sockmap and sk_msg: Zero-Copy TCP Redirection and Custom Proto Struct Rewriting"
date: "2026-12-31T11:31:56.000Z"
description: "A deep technical analysis of eBPF BPF_MAP_TYPE_SOCKMAP internals, sk_prot function pointer mutation, tcp_bpf_sendmsg mechanics, and bypassing the Linux TCP/IP stack for local IPC."
---

Modern service meshes and local container architectures push millions of packets per second through the Linux networking stack. When two containers on the same host communicate over loopback or virtual ethernet (veth) pairs, every byte traverses a massive wall of kernel abstraction. The packet is framed into a socket buffer (sk_buff), pushed down through the TCP layer, passed across IP routing tables, processed by netfilter rules, handed to virtual device drivers, scheduled via softirqs, pushed back up through the destination network stack, and finally placed in the receiving socket queue. This entire journey happens even when both endpoints reside in the exact same kernel memory space.

Linux eBPF provides a mechanism to entirely bypass the L2 to L4 network stack for local socket communication. Using sockmaps (BPF_MAP_TYPE_SOCKMAP or BPF_MAP_TYPE_SOCKHASH) and sk_msg programs, the kernel dynamically rewrites socket operation function pointers at runtime. Data sent by an application via sendmsg or write is intercepted at the transport layer socket boundary and routed directly into the destination socket ingress queue, skipping IP routing, netfilter, packet framing, and softirq scheduling.

The mechanics of this system rely on kernel data structure mutations, function pointer swapping, and zero-copy scatter-gather lists.

```mermaid
graph TD
    subgraph Standard Local TCP Traversal
        A[App A sendmsg] --> B[sys_sendmsg]
        B --> C[tcp_sendmsg]
        C --> D[IP Routing & Netfilter Hooks]
        D --> E[veth / Loopback Device Drivers]
        E --> F[SoftIRQ NET_RX Handler]
        F --> G[tcp_v4_rcv]
        G --> H[Socket Ingress Queue]
        H --> I[App B recvmsg]
    end

    subgraph eBPF Sockmap Direct Route
        J[App A sendmsg] --> K[tcp_bpf_sendmsg]
        K --> L[BPF sk_msg Program Execution]
        L -->|bpf_msg_redirect_hash| M[sk_psock Ingress Queue]
        M --> N[Wake up App B sk_data_ready]
        N --> O[App B recvmsg]
    end
```

To understand how sockmaps bypass the kernel network path, you must look at how the Linux kernel represents sockets. At the bottom of the networking abstraction sits struct sock. This structure contains a pointer named sk_prot, which points to a struct proto containing operational function pointers for transport layer behavior. For standard IPv4 TCP sockets, sk_prot points to tcp_prot, which defines pointers to functions like tcp_sendmsg, tcp_recvmsg, tcp_close, and tcp_read_sock.

When user space executes a write or sendmsg syscall on a socket file descriptor, the kernel drops into sys_sendmsg, resolves the file descriptor to its underlying struct socket, and immediately calls sk->sk_prot->sendmsg(). Under normal circumstances, this fires tcp_sendmsg, initiating TCP segment allocation, congestion control tracking, sequence number assignment, and lower-layer packet handoffs.

Everything changes when a socket file descriptor is inserted into an eBPF map of type BPF_MAP_TYPE_SOCKMAP or BPF_MAP_TYPE_SOCKHASH using the bpf_map_update_elem syscall or helper. The kernel intercepts this insertion inside net/core/sock_map.c and attaches an internal helper structure called struct sk_psock to the socket.

During psock initialization, the kernel invokes tcp_bpf_update_proto(). This function performs runtime mutation of the socket's prototype operations structure. The kernel creates a dynamic copy of the original proto struct, backs up the original function pointers, and overwrites sk->sk_prot with custom eBPF variant function pointers. Specifically, sk->sk_prot->sendmsg is replaced with tcp_bpf_sendmsg, sk->sk_prot->recvmsg is replaced with tcp_bpf_recvmsg, and sk->sk_prot->close is replaced with tcp_bpf_close.

From that exact moment onward, user space applications executing sendmsg on that socket no longer invoke the standard TCP stack code path. The kernel hijacked the socket's internal dispatch table at runtime.

When user space writes data to a sockmap-enabled socket, control transfers directly to tcp_bpf_sendmsg. The goal of this function is to package user-space memory buffers into an eBPF-compatible container, execute attached BPF programs, and perform target socket redirection without allocating sk_buff instances or calculating TCP checksums.

The kernel allocates a struct sk_msg object on the kernel stack. An sk_msg wraps a scatterlist array, which represents an array of physical memory pages hosting payload data. The kernel iterates through the iovec buffers provided by user space, pins or copies the user memory pages, and populates the scatterlist elements within the sk_msg structure. Crucially, no network headers (Ethernet, IP, or TCP) are attached to this memory layout. It remains pure application payload.

Once the sk_msg structure is populated, tcp_bpf_sendmsg invokes the eBPF program attached to the sockmap using bpf_prog_run_pin_on_cpu. The attached program must be of type BPF_PROG_TYPE_SK_MSG.

The sk_msg context exposed to the eBPF bytecode presents direct pointers to the start and end of the payload buffer slice via msg->data and msg->data_end. This allows eBPF bytecode to inspect Layer 7 protocol contents inline. A BPF program can parse HTTP/1.1 request lines, inspect gRPC headers, or check custom protocol magic bytes directly inside the message payload before deciding where the data should travel.

Inside the sk_msg eBPF program, the developer evaluates the message context and calls the kernel helper bpf_msg_redirect_map or bpf_msg_redirect_hash. These helpers accept the map target, a lookup key (such as a target socket index or hash key representing a connection tuple), and flags.

```mermaid
sequenceDiagram
    autonumber
    participant App as User App A
    participant Hijack as tcp_bpf_sendmsg
    participant BPF as BPF sk_msg Prog
    participant Target as Target Sock (psock)
    participant Reader as User App B

    App->>Hijack: sendmsg(fd, buf, len)
    Hijack->>Hijack: Build struct sk_msg & scatterlist
    Hijack->>BPF: Run BPF_PROG_TYPE_SK_MSG
    BPF->>BPF: Parse payload via msg->data
    BPF->>Hijack: Return SK_PASS + bpf_msg_redirect_hash()
    Hijack->>Target: Append sk_msg to psock->ingress_msg
    Hijack->>Target: Trigger sk_data_ready callback
    Target->>Reader: Wake up epoll / unblock recvmsg
    Reader->>Target: recvmsg() consumes scatterlist directly
```

When bpf_msg_redirect_hash runs, the kernel performs an RCU-protected lookup inside the target sockmap using the provided key. If a matching target socket is located, the helper sets internal metadata flags on the sk_msg, storing a reference to the destination struct sock and setting the redirection verdict to SK_PASS.

The eBPF program completes execution and returns a verdict code to tcp_bpf_sendmsg. If the program returns SK_DROP, tcp_bpf_sendmsg calls sk_msg_free to release the scatterlist pages, drops the message, and returns an error like EACCES back to the calling user space application. If the program returns SK_PASS without a redirection helper call, data drops back into the standard TCP fallback path, invoking standard kernel tcp_sendmsg to send the packet down the traditional network stack.

When SK_PASS is returned alongside a valid redirection target set by bpf_msg_redirect_map, tcp_bpf_sendmsg enters tcp_bpf_send_verdict. This function bypasses lower network processing entirely. Instead of constructing an sk_buff, it transfers ownership of the sk_msg scatterlist directly to the destination socket's ingress queue.

The kernel retrieves the destination socket's struct sk_psock reference. It acquires the destination socket's ingress lock and enqueues the sk_msg onto the psock->ingress_msg tail queue. Once enqueued, the kernel invokes the destination socket's original sk_data_ready callback. This signals any thread waiting on epoll, poll, or select for the destination socket file descriptor, waking up the receiver process immediately.

When the receiving application calls recvmsg or read on its socket file descriptor, its overwritten function pointer tcp_bpf_recvmsg executes. Instead of looking for TCP socket buffers in the standard socket receive queue, tcp_bpf_recvmsg first checks its internal psock->ingress_msg list. It dequeues the pending sk_msg structure, copies the scatterlist page contents directly into the receiving application's user-space memory buffer, decrements socket memory accounting counters, and returns.

Not a single IP header was parsed. No netfilter tables were evaluated. No TCP state machines were updated, and no device drivers were touched. The entire transfer operated as an asynchronous kernel-mediated memory copy between two socket interfaces.

Beyond sendmsg interception using sk_msg programs, sockmaps support incoming packet stream interception using sk_skb programs combined with the kernel stream parser (strparser) framework. This path is used when packets arrive from an external network interface or peer endpoint over a real TCP connection and need to be redirected to a local proxy socket (such as Envoy or HAProxy) without ascending through local IP routing tables.

When raw network packets arrive at a physical or virtual NIC, they are processed by standard driver NAPI loops and formatted into sk_buff structures. If the receiving TCP socket is enrolled in a sockmap equipped with an eBPF parse program (BPF_PROG_TYPE_SK_SKB with BPF_SK_SKB_STREAM_PARSER), the kernel hands incoming bytes to strparser.

The parse eBPF program runs first to inspect stream byte offsets. It informs strparser how many bytes constitute a complete application-level message frame (for example, reading an HTTP length header). Once strparser accumulates a full frame, it hands the sk_buff to the eBPF verdict program (BPF_SK_SKB_STREAM_VERDICT).

The verdict program calls bpf_sk_redirect_map or bpf_sk_redirect_hash. If redirected, the kernel detaches the sk_buff from the current TCP connection context, clears transport-specific metadata flags, and enqueues the sk_buff directly into the ingress queue of the target socket via sk_receive_skb. This avoids passing the packet through the local IP stack a second time when bridging connections across network namespaces.

Executing zero-copy queue manipulation across concurrent threads requires strict locking synchronization and precise socket memory tracking within the kernel.

Every struct sock maintains memory allocation limits represented by sk_wmem_queued (write memory queued) and sk_rmem_alloc (receive memory allocated). When tcp_bpf_sendmsg redirects an sk_msg, it must charge the destination socket's memory budget. If the destination socket's ingress queue memory usage exceeds sk_rcvbuf limits, tcp_bpf_sendmsg cannot enqueue the message. In this scenario, the kernel applies backpressure, blocking the sending application or returning EAGAIN if the socket is configured as non-blocking.

Socket destruction requires careful cleanup of mutated function pointers. If a socket participating in a sockmap closes, the kernel triggers tcp_bpf_close. This function acquires the sockmap lock, unlinks the struct sk_psock from the socket, flushes any unread sk_msg objects remaining in psock->ingress_msg, restores the original sk->sk_prot pointer back to standard tcp_prot, and frees the psock wrapper. This guarantees that socket teardown leaves no dangling function pointers or leaked kernel scatterlists.

Using eBPF sockmaps fundamentally shifts local inter-process communication. By mutating the socket's internal prototype jump tables at runtime, eBPF turns complex network protocol stacks into zero-copy, memory-efficient data conduits directly inside the kernel.
