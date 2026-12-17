---
title: "Identity Crisis: The Internals of Linux User Namespace UID/GID Mapping"
date: "2026-12-17T10:26:11.000Z"
description: "A deep dive into how the Linux kernel uses mapping tables and setuid helpers to translate identities and enable rootless container execution."
---

If you've ever run a container without sudo, you've probably wondered how the root user inside that container doesn't actually have power over your machine. The magic trick relies on a specific kernel feature called the User Namespace. While other namespaces isolate what a process can see, like files or network interfaces, the User Namespace isolates who the process is. It is the foundation of rootless containers, and the internals are all about a clever translation layer between what the container thinks is a UID and what the host kernel actually records. 

Inside the kernel, every process carries a set of credentials including a UID and a GID. When a process enters a new User Namespace using the clone or unshare syscalls, it starts with a blank slate. For that process to interact with the file system or perform any action that requires permission, the kernel needs to know how to map those local identities back to the global identities of the host. This translation isn't just a suggestion. It's a hard coded mapping table that the kernel consults every time a syscall crosses the namespace boundary.

```mermaid
sequenceDiagram
    participant U as User Process (UID 1000)
    participant K as Kernel (User Namespace)
    participant FS as File System (Host)

    U->>K: unshare(CLONE_NEWUSER)
    Note over K: Process is now UID 0 in New NS
    K->>K: Set up /proc/self/uid_map
    Note over K: Map: 0 (NS) -> 1000 (Host)
    U->>K: open("/etc/shadow", O_RDWR)
    K->>K: Translate UID 0 (NS) to UID 1000 (Host)
    K->>FS: Permission Check (UID 1000)
    FS-->>K: EACCES (Permission Denied)
    K-->>U: EACCES
```

The mapping is defined in two specific files in the proc filesystem: /proc/[pid]/uid_map and /proc/[pid]/gid_map. The format of these files is a simple three-column table. The first column is the starting ID inside the namespace. The second column is the starting ID on the host. The third column is the length of the range. For a basic rootless container, you might see a mapping like 0 1000 1. This means that UID 0 inside the container is exactly UID 1000 on your host. If the containerized process tries to write a file, the kernel sees it as UID 0 in the namespace, looks at the map, finds the 1000 on the host, and performs the disk I/O using your actual user permissions. 

Things get more complex when you need a range of UIDs. A typical container wants to run multiple services, perhaps a web server as UID 0 and a database as UID 999. To allow this without giving the user access to other real users on the system, Linux uses subordinate UIDs. These are defined in /etc/subuid and /etc/subgid. These files act as a registry of ID blocks that the system administrator has delegated to specific users. If your user is assigned the range 100000 to 165535, you have 65536 IDs you can use inside your namespaces however you want.

Setting up these mappings is a bit of a chicken and egg problem. An unprivileged user cannot just write to uid_map to map themselves to root. That would be a massive security hole. To solve this, most distributions ship with setuid helper binaries called newuidmap and newgidmap. These helpers have the privilege to write to the map files but only after they verify that the requested mapping falls within the ranges allowed in /etc/subuid for that specific user. 

```mermaid
graph TD
    A[Unprivileged User] --> B[unshare -U]
    B --> C[Process in New User NS]
    C --> D{Need Mappings?}
    D --> E[Exec newuidmap PID 0 1000 1 1 100000 65536]
    E --> F[newuidmap checks /etc/subuid]
    F --> G[newuidmap writes to /proc/PID/uid_map]
    G --> H[Kernel Validates and Locks Map]
```

The kernel's role in this is strictly mathematical. Whenever a process makes a syscall like fstat, the kernel takes the stored UID of the file, which is in the global namespace, and works backward through the map to show the process the local UID. If the file is owned by host UID 100000 and the map says 1 100000 65536, the process inside the container sees the file as being owned by UID 1. If the global UID doesn't exist in the mapping table, the kernel usually presents it as the 'overflow' UID, which is typically 65534 or the 'nobody' user. This prevents the process from even knowing who the real owner is if that owner isn't part of the allocated sandbox.

Capabilities are also scoped by the User Namespace. If you have CAP_NET_ADMIN in a new User Namespace, you can configure virtual network interfaces that belong to that namespace. However, you still have zero power over the physical eth0 on the host because your capability is tied to your namespace identity. The kernel checks the user namespace of the process against the user namespace that 'owns' the resource. If they don't match, the capability is ignored. This nested ownership is what makes it safe to give 'root' to a user in a container. They are the king of a very small, very isolated castle.
