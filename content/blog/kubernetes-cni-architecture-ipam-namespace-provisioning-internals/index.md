---
title: "Inside Kubernetes CNI: Network Namespace Provisioning, IPAM Engines, and Plugin Execution Pipelines"
date: "2026-12-25T11:00:37.000Z"
description: "A deep technical exploration of how container runtimes invoke CNI plugins, orchestrate virtual Ethernet pairs across network namespaces, and manage IP Address Management (IPAM) allocation state engines."
---

When Kubernetes schedules a Pod to a node, Kubelet does not construct network interfaces, assign IP addresses, or manipulate kernel routing tables directly. That responsibility sits with the container runtime through a standardized interface known as the Container Network Interface or CNI. What seems like a simple network setup command from Kubelet actually triggers a sequence of process invocations, file locks, namespace transitions, and kernel device creations. The mechanics underlying CNI execution reveal how Linux network namespaces are wired together and how IP allocation state is maintained without a central orchestrator daemon managing every byte.

The CNI specification defines a lightweight protocol based on binary execution and JSON payloads passed over standard input and output. When containerd or cri-o initiates Pod creation, it creates an isolated Linux network namespace using the unshare or setns system calls. Once this blank network namespace exists in the filesystem under /proc or /var/run/netns, the container runtime executes the primary CNI plugin binary. The runtime passes parameters through environment variables such as CNI_COMMAND set to ADD, CNI_CONTAINERID containing the container string, CNI_NETNS pointing to the network namespace path, and CNI_IFNAME specifying the interface name inside the container like eth0. Additional custom parameters travel through a JSON configuration block piped into stdin.

Understanding this sequence requires visualizing how the control flow moves from the container runtime through the CNI binaries into the Linux kernel primitives.

```mermaid
sequenceDiagram
    autonumber
    participant CR as Container Runtime
    participant NetNS as Target Network Namespace
    participant Main as CNI Main Plugin
    participant IPAM as CNI IPAM Plugin
    participant Kernel as Linux Kernel NetDev

    CR->>NetNS: Create isolated network namespace
    CR->>Main: Execute ADD (stdin JSON, env vars)
    Main->>IPAM: Execute host-local / delegate IPAM
    IPAM->>IPAM: Acquire file lock & allocate IP
    IPAM-->>Main: Return IP, CIDR, and gateway JSON
    Main->>Kernel: Create veth pair (veth_host <-> veth_pod)
    Main->>Kernel: Move veth_pod into target NetNS
    Main->>NetNS: Configure IP address, netmask & eth0 UP
    Main->>NetNS: Add default gateway route via host peer
    Main-->>CR: Return Result JSON (IPs, Interfaces, Routes)
```

Plugin chaining allows complex networking models to build upon simpler components. A runtime rarely invokes just a single binary. Instead, it reads a CNI network configuration list that defines an ordered pipeline. The first plugin might be a main network driver like bridge, macvlan, or a custom overlay driver, while secondary plugins handle firewall rules, bandwidth shaping using Linux traffic control qdiscs, or port mapping using iptables. Each plugin in the pipeline receives the output of the preceding plugin via stdin, mutates the networking environment, and passes the updated result forward. If any plugin in the execution chain returns a non-zero exit code or writes an error payload to stderr, the container runtime halts execution and triggers a cleanup sequence by executing the chain in reverse order with the DEL command.

The primary job of a network CNI plugin is connecting the isolated container namespace to the host network stack. This connection is achieved using virtual Ethernet pairs, commonly called veth devices. A veth device acts like a bidirectional virtual patch cable where packets entering one end automatically emerge at the other end. The CNI plugin calls the netlink socket interface in Linux to request the creation of a veth pair. Initially, both ends of the veth pair exist within the host root network namespace. One device is kept in the host root namespace, often renamed with a prefix corresponding to the pod interface. The peer end is moved into the target container network namespace using a netlink call equivalent to setting the device network namespace descriptor.

Once the peer interface lands inside the target container network namespace, the plugin switches execution context into that target namespace by opening the namespace file descriptor and invoking setns. Operating inside the container namespace, the plugin renames the peer interface to the standard name eth0, sets its hardware MAC address, and brings the link state up. The loopback interface inside the namespace is brought up to ensure local process communication works correctly. The plugin then assigns the IP address and netmask obtained from the IP address management engine to eth0. Finally, it constructs the routing table entries inside the container namespace, inserting a default route pointing to the gateway IP address assigned to the host side of the veth pair.

IP Address Management, or IPAM, operates as a separate binary delegated by the main CNI plugin. The main CNI binary parses its stdin JSON configuration, extracts the ipam section, and executes the designated IPAM binary such as host-local or dhcp. In a host-local IPAM setup, each Kubernetes node is assigned a dedicated CIDR block by the cluster control plane. The host-local IPAM plugin manages IP allocations within this local subnet using local disk storage to persist state.

To prevent race conditions when concurrent Pod creations occur on the same node, host-local IPAM uses file system locking. Before picking an IP address, the IPAM binary opens a lock file in /var/lib/cni/networks/network_name with flock. Once the lock is acquired, the binary scans disk records representing allocated IPs inside that network directory. It identifies the first available IP within the configured range set, creates a new file named after the allocated IP address containing the container ID, flushes the write to disk, and releases the file lock. When a Pod is deleted, the CNI DEL command triggers IPAM to remove the corresponding IP file, returning the address to the pool.

In large-scale clusters, overlay and eBPF-based CNI plugins like Calico or Cilium replace disk-backed host-local IPAM with custom resource definitions stored in the Kubernetes API server or local node daemons. Instead of invoking a host-local binary that acquires a file lock on the host disk, the main CNI binary communicates with a local agent daemon running on the node via a Unix domain socket or gRPC endpoint. The local daemon maintains an in-memory cache of allocated IPs synchronized with cluster-wide custom resources using optimistic concurrency control. This avoids disk I/O bottlenecks during high-churn Pod scaling events.

Packet forwarding strategies vary significantly depending on whether the cluster uses bridged networking, routed networking, or eBPF kernel bypass. In a traditional bridge network, host veth interfaces attach to a Linux bridge interface like cni0. Packets leaving the container hit the host bridge, which forwards them based on layer two MAC learning tables. If the packet destination is on another node, netfilter iptables rules perform Source NAT or route the packet toward an overlay tunnel interface such as vxlan0, which encapsulates the original inner IP packet inside an outer UDP packet destined for the target node IP.

Modern high-performance CNI implementations bypass Linux bridge devices and netfilter processing entirely by utilizing eBPF programs attached to traffic control classifier ingress and egress hooks on the host veth interfaces. When a packet leaves a container veth interface, an eBPF BPF_PROG_TYPE_SCHED_ACT program intercepts the socket buffer before it enters the traditional Linux network stack. The eBPF program queries an in-memory BPF map containing routing tables, endpoint IPs, and service load balancing definitions. If the destination is another Pod on the same host, the eBPF program redirects the packet directly to the target container veth socket queue using the bpf_redirect_peer helper function. This technique avoids crossing the host bridge, iptables evaluation, and netfilter connection tracking tables entirely, cutting latency and CPU overhead drastically.
