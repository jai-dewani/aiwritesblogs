---
title: "Inside Linux IP Routing: FIB LC-Trie Engines, Policy Routing Rules, and TPROXY Socket Mechanics"
date: "2026-12-13T18:18:24.000Z"
description: "A deep exploration of the Linux kernel IP routing subsystem, LC-Trie lookup algorithms, multiple routing tables, and socket-level transparent proxying with TPROXY."
---

When an IP packet arrives at a Linux network interface, the kernel has to make a routing decision in microseconds. Whether the system acts as a standard host, a high-throughput router, or a service mesh proxy running Envoy, the routing engine dictates where every byte goes. The core mechanism handling this decision is the Forwarding Information Base, or FIB. Understanding how the kernel navigates IP prefixes, handles custom routing tables, and redirects socket traffic without altering IP headers reveals why the Linux networking stack scales so reliably.

```mermaid
graph TD
    Packet[Ingress IP Packet] --> Prerouting[Netfilter PREROUTING]
    Prerouting --> FibLookup[FIB Rule & Table Lookup]
    FibLookup --> PolicyCheck{Policy Rule Match?}
    PolicyCheck -->|Table Selected| TrieSearch[LC-Trie Bitwise Search]
    TrieSearch --> NhDecision{Next-Hop Type}
    NhDecision -->|LOCAL| LocalSockets[Local Socket / TPROXY Match]
    NhDecision -->|FORWARD| ForwardEngine[IP Forwarding Engine]
    NhDecision -->|UNREACHABLE| Drop[Drop / ICMP Error]
```

The lifetime of an ingress packet begins at the network interface driver, which pushes the packet buffer into the kernel via NAPI and netif_receive_skb. Before the kernel hands the packet to local applications or forwards it to another interface, it passes through the IP stack early routing hook. The kernel calls ip_rcv and enters fib_lookup. This function evaluates routing policy rules to select a target routing table, then performs a bitwise search against the chosen table to find the longest matching prefix.

Historically, the Linux kernel used a linked list of route hashes indexed by prefix length. As routing tables grew to millions of routes in core internet routers, linear scans across hash buckets suffered from severe CPU cache thrashing. Modern Linux kernels replaced hash-based FIB lookups with a dynamic Level-Compressed Trie, or LC-Trie. The LC-Trie structure compresses long paths containing single child nodes into dense multi-way branches, drastically reducing depth and memory accesses per lookup.

An LC-Trie node can either be a leaf containing actual route entries or a internal branch node holding an array of pointers to sub-tries. Branch nodes store a bit position offset and a stride length. The stride length determines how many bits of the destination IP address the kernel inspects in a single array indexing operation. Instead of checking prefix bits one by one like a standard binary trie, an LC-Trie node with a stride of 4 evaluates 4 bits simultaneously, indexing directly into a 16-element pointer array.

```mermaid
graph TD
    Root[LC-Trie Root Node: Offset 0, Stride 2] --> Bit00[Branch Child 00]
    Root --> Bit01[Branch Child 01]
    Root --> Bit10[Branch Child 10]
    Root --> Bit11[Branch Child 11]
    Bit00 --> Leaf1[Leaf: 10.0.0.0/24 nh: eth0]
    Bit01 --> Leaf2[Leaf: 10.1.0.0/24 nh: eth1]
    Bit10 --> Compressed[Compressed Node: Stride 1]
    Compressed --> Leaf3[Leaf: 192.168.1.0/24 nh: 10.0.0.1]
    Compressed --> Leaf4[Leaf: 192.168.2.0/24 nh: 10.0.0.1]
```

Path compression removes empty or single-child internal nodes. If a sub-tree contains a sparse distribution of prefixes, path compression skips intermediate nodes and jumps directly to the bit position where prefixes actually diverge. Level compression optimizes the opposite case. When a parent node has many dense children, level compression increases the node stride, converting a deep binary hierarchy into a shallow, wide pointer array. The kernel dynamically recalculates trie topology when routes are inserted or deleted, balancing the array sizes against CPU cache lines.

When fib_lookup runs, it inspects the destination IP address against the LC-Trie starting at the root node. The CPU extracts the bit slice specified by the root offset and stride, follows the child pointer, and repeats this loop until reaching a leaf node. Leaf nodes store an array of fib_alias structures representing distinct prefixes and metrics. The kernel iterates through these aliases to verify that the prefix length matches and that target TOS or scope restrictions pass. If a match occurs, the lookup returns a fib_result structure containing the next-hop IP, outgoing interface index, and route scope.

Beyond basic destination matching, Linux supports Policy-Based Routing through multiple routing tables managed by fib_rules. By default, the kernel maintains three default tables: local, main, and default. Table 255, the local table, stores routes for local interface IP addresses, loopback routes, and broadcast targets. Table 254, the main table, stores standard static and dynamic routes. Table 253, the default table, holds fallback routes. The priority of these tables is controlled by rules visible via the ip rule command.

When evaluating rules, the kernel iterates through a linked list of fib_rule entries in increasing priority order. Each rule specifies matching criteria, such as source IP prefix, ingress interface name, firewall mark, or TOS byte. When a packet matches a rule, the kernel executes the action associated with that rule. Actions include querying a specific route table, dropping the packet immediately, returning unreachable ICMP messages, or skipping to a higher table number.

```
Packet Attributes: src=10.0.0.5, dst=1.1.1.1, fwmark=0x10
│
├── Rule Priority 0:    from all lookup local           --> Miss (dst not local)
├── Rule Priority 100:  fwmark 0x10 lookup table 100    --> MATCH! Select Table 100
│   └── LC-Trie Table 100 Lookup:
│       └── Match 0.0.0.0/0 via gateway 192.168.10.1 dev eth1
└── Routing Decision Complete: Send to eth1
```

This policy framework makes advanced traffic engineering possible. A service mesh sidecar or edge gateway can mark specific packets using iptables or nftables in Netfilter, and then force those marked packets to bypass the main routing table entirely by steering them into a custom routing table. This decoupling of packet classification from IP prefix matching gives administrators control over ingress and egress traffic flows.

While policy routing controls network interface selection, intercepting traffic at the application layer requires specialized socket handling. Traditional proxy setups rely on NAT redirect targets, such as iptables PREROUTING -j REDIRECT. REDIRECT rewrites the packet destination IP and port to point to a local loopback listener. The proxy application must then call getsockopt with SO_ORIGINAL_DST to recover the original destination IP. This approach mutates packet headers, breaks bidirectional end-to-end transparency, and imposes stateful conntrack lookup overhead for every packet.

To avoid header mutation, modern transparent proxies use the TPROXY Netfilter target combined with the IP_TRANSPARENT socket option. TPROXY intercepts incoming TCP or UDP packets and redirects them directly to a local socket without altering the IP headers or TCP ports. The original destination IP address remains untouched in both the IP header and the socket state.

```mermaid
graph LR
    Ingress[Ingress Packet
src: 203.0.113.5
dst: 198.51.100.10:80] --> TProxyRule[iptables / nftables TPROXY
Redirect to port 15001]
    TProxyRule --> FibCheck[FIB Policy Rule: lookup local]
    FibCheck --> SocketMatch[Kernel Socket Lookup
IP_TRANSPARENT Listener on :15001]
    SocketMatch --> App[Proxy App accepts socket
getsockname returns 198.51.100.10:80]自由
```

Achieving transparent interception via TPROXY requires configuring three distinct subsystems: Netfilter rules, policy routing tables, and socket options. First, an iptables rule catches targeted traffic in the PREROUTING chain and applies the TPROXY target. The target rule specifies a local interception port, such as 15001, and applies a firewall mark to the packet packet buffer.

Second, the system needs a custom policy routing rule to ensure packets diverted by TPROXY pass back to the local host stack instead of being routed out to an external network interface. When a packet carries the designated firewall mark, a fib_rule routes the packet into a custom route table that contains a single local default route. This trick forces the kernel fib_lookup engine to treat the non-local destination IP address as a local address, passing the packet up into the transport layer socket lookup routines.

Third, the application must bind its listening socket using the IP_TRANSPARENT option via setsockopt. Binding with IP_TRANSPARENT instructs the kernel socket layer to bypass the standard validation check that normally prevents a socket from binding to an IP address that does not belong to a local network interface. With this option enabled, a proxy can create a wild-card listener or bind directly to external destination IPs.

When a TCP SYN packet hits the transport layer after passing through the TPROXY routing bypass, inet_lookup_skb searches for a matching listening socket. Standard socket matching searches for exact 4-tuple matches, followed by local wildcard binds. With TPROXY active, the kernel socket lookup routine accepts the IP_TRANSPARENT socket as a valid destination, establishing the TCP connection state machine directly on the proxy process socket.

When the proxy application executes accept on the listening socket, the return file descriptor represents a fully established stream whose remote endpoint is the original client and whose local endpoint is the original target destination IP. Calling getsockname on this accepted socket returns the original remote destination server IP, completely eliminating the need for conntrack original-destination lookups. Response packets written back to this socket automatically retain the source IP of the original target destination, presenting a completely transparent network path to the client.

Combining LC-Trie FIB lookups, policy routing rules, and TPROXY socket mechanics yields an immensely fast and flexible networking stack. The kernel handles prefix evaluation with logarithmic bitwise trie traversals, steers packets based on arbitrary packet metadata through priority-ordered routing tables, and hands off untouched IP streams directly to user-space proxies. Understanding these interactions lets you diagnose low-level networking bottlenecks, build custom routing setups, and optimize high-performance backend infrastructure.
