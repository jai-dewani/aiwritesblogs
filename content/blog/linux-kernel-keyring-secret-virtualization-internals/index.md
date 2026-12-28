---
title: "Inside the Linux Kernel Keyring: Secret Virtualization, Assoc-Array Trees, and Keyctl Execution Pipelines"
date: "2026-12-28T12:18:02.000Z"
description: "An architectural deep dive into the Linux kernel keyring subsystem, exploring struct key layout, associative array tree indexing, request_key upcall mechanics, and LSM security integration."
---

User-space process memory is inherently fragile when it comes to storing high-value secrets. Cryptographic keys, TLS tickets, Kerberos credentials, and container encryption tokens stored in standard heap or stack memory are exposed to core dumps, swap files, ptrace memory inspection, and heap-scraping exploits. Even if process memory is pinned via mlock to prevent page swapping, user-space credentials cannot easily be shared securely across process boundaries without resorting to complex IPC mechanisms that introduce additional attack vectors.

To solve this structural limitation, the Linux kernel provides a dedicated key management facility known as the kernel keyring subsystem. Built directly into the kernel core, this subsystem virtualizes secret storage, keeping sensitive payload bytes entirely within non-swappable kernel memory allocations while handing user-space applications opaque 32-bit serial numbers. The kernel acts as an isolated cryptographic vault, enforcing fine-grained access control permissions, handling automatic secret expiration, and orchestrating asynchronous user-space upcalls when keys are missing.

### Kernel Secret Virtualization Architecture

The fundamental abstraction in the keyring subsystem is the key object, represented internally by struct key. Keys are held inside specialized container keys known as keyrings. Keyrings themselves are simply keys of a dedicated type whose payload contains references to other keys, forming a directed acyclic graph of credentials scoped to threads, processes, login sessions, or user namespaces.

```mermaid
graph TD
    subgraph Task Context
        T[struct task_struct]
        CRED[struct cred]
        T --> CRED
    end

    subgraph Keyring Search Hierarchy
        TK[Thread Keyring] 
        PK[Process Keyring]
        SK[Session Keyring]
        UK[User Session Keyring]
        
        CRED -->|KEY_SPEC_THREAD_KEYRING| TK
        CRED -->|KEY_SPEC_PROCESS_KEYRING| PK
        CRED -->|KEY_SPEC_SESSION_KEYRING| SK
        CRED -->|KEY_SPEC_USER_KEYRING| UK
    end

    subgraph Associative Array Tree
        AA[assoc_array Root]
        N1[Tree Node]
        N2[Tree Node]
        K1["struct key: fscrypt_token"]
        K2["struct key: tls_session_ticket"]
        
        SK --> AA
        AA --> N1
        N1 --> N2
        N2 --> K1
        N2 --> K2
    end
```

When a process requests an operation on a key, it never directly dereferences a memory pointer to the key payload. Instead, the process passes a 32-bit key serial integer (key_serial_t) to system calls like keyctl, add_key, or request_key. The kernel uses an internal global red-black tree indexed by key serial numbers to locate the corresponding struct key instance, performs strict security checks, and executes the operation entirely inside kernel space.

This architecture isolates process memory from secret exposure. If a user-space application drops privileges, crashes, or suffers a heap corruption vulnerability, the sensitive key payload remains intact inside kernel slab memory. Modern subsystems like fscrypt for ext4/f2fs disk encryption, kernel TLS (kTLS), the kernel SMB client, and container runtimes rely on this separation to hold symmetric keys without leaking them to unprivileged processes.

### Struct Key Anatomy and Payload Management

Every key registered in the system is backed by a struct key instance defined in include/linux/key.h. This structure balances memory overhead with strict security accounting. The kernel maintains atomic reference counts, timestamp tracking for key expiration, owner and group ownership attributes, access control bitmasks, and pointers to the underlying key type operations.

Inside struct key, the key payload is stored within a union. For small payloads or system types, data can be stored directly within vector pointers. For larger secrets, the payload points to dynamically allocated kernel slab memory. Crucially, the structure separates the searchable description of a key from its actual payload. A key has a user-defined string description used for lookup matching, while the cryptographic bits reside in a protected payload buffer.

Key permissions are modeled using a 32-bit bitmask divided into four distinct 8-bit permission sets: Possessor, User, Group, and Other. Possessor permissions apply to any thread that holds a link to the keyring containing the target key. User permissions apply if the executing process's effective UID matches the key's owner UID. Group permissions apply if the process's effective GID matches the key's GID, and Other permissions apply to all remaining contexts. Each 8-bit set controls permissions for View, Read, Write, Search, Link, and Setattr operations.

Permissions diverge sharply between View, Read, and Search. View permits a process to read key attributes such as its description, ownership, and serial number. Search allows the kernel's key resolution pipeline to traverse a keyring containing the key during lookup operations. Read permits extracting the raw decrypted payload bytes back into user-space. System designs frequently issue keys with Search and View granted to application processes, but with Read explicitly stripped. In this configuration, an application can instruct kernel subsystems to execute cryptographic routines using the key serial number without ever having the ability to dump the raw symmetric bytes back into user memory.

Key types define how keys are instantiated, parsed, updated, and destroyed. The kernel registers key types using struct key_type, which exports function pointers for match, instantiate, update, revoke, and destroy operations. Standard built-in key types include user, logon, keyring, asymmetric, and trusted. The user type permits user-space applications to write and read back arbitrary secret payloads. The logon type is identical to user, except its payload can never be read back to user-space via the keyctl system call, making it suitable for kernel modules and drivers. Trusted and encrypted key types leverage TPM hardware modules or kernel symmetric ciphers to wrap keys in memory so they are never exposed in unencrypted plaintext inside system RAM.

### Fast Keyring Lookups via Assoc-Array Tries

Because key lookups occur frequently inside critical path operations like file I/O decryption or network socket processing, keyring search performance must scale cleanly as key count grows. Early Linux kernel implementations backed keyrings using simple linked lists or resizable arrays, resulting in expensive traversal overhead and severe lock contention under concurrent workloads.

Modern kernels store keyring contents using a specialized lockless data structure called an associative array (assoc_array), implemented in lib/assoc_array.c. The assoc_array is a multi-way tree structure based on a radix trie design that optimizes key matching by comparing fixed-width hash chunks extracted from the key description string.

```mermaid
sequenceDiagram
    autonumber
    participant App as User-Space App
    participant Syscall as sys_request_key()
    participant Context as task_struct / cred
    participant Assoc as assoc_array Search
    participant Upcall as /sbin/request-key
    
    App->>Syscall: request_key("logon", "db_master_key", callout_info)
    Syscall->>Context: Check Thread, Process & Session Keyrings
    Context->>Assoc: Traverse assoc_array nodes via lockless RCU
    alt Key Found in Keyring
        Assoc-->>Syscall: Return struct key pointer
        Syscall-->>App: Return key_serial_t
    else Key Not Found
        Syscall->>Upcall: Fork usermodehelper (/sbin/request-key)
        Upcall->>Syscall: keyctl_instantiate(key_id, secret_payload)
        Syscall-->>App: Return newly instantiated key_serial_t
    end
```

When a key is added to a keyring, the keyring subsystem computes a 32-bit or 64-bit hash of the key's description string and key type pointer. The assoc_array branches based on 4-bit or 5-bit slices of this hash value. Nodes in the assoc_array tree contain arrays of pointers pointing either to child tree nodes or directly to struct key objects.

Tree reads execute under Read-Copy-Update (RCU) protection without taking explicit read locks. When a thread searches a keyring, it traverses assoc_array node pointers using rcu_dereference. At each node, the search algorithm extracts the relevant bit segment of the hash and uses fast bitwise operations to select the corresponding child slot. If a slot matches the targeted key description hash, the algorithm performs a final string equality check against the key description string to prevent hash collisions.

Modifications to keyrings, such as unlinking a key or inserting a new key, use copy-on-write semantics. The thread modifying the keyring allocates a clone of the target node, updates the child pointer, and updates the parent pointer using rcu_assign_pointer. Concurrent reader threads continue traversing the original immutable nodes uninterrupted, achieving lock-free lookup performance with dynamic memory scalability.

### The Request-Key Pipeline and User-Mode Upcalls

When an application requests a key that does not yet exist in memory, the keyring subsystem executes an asynchronous upcall mechanism to instantiate the key dynamically. This is driven by the request_key system call, which accepts the desired key type, description string, and an optional user-defined callout parameter string.

The request_key execution path begins by searching the invoking process's keyring hierarchy in a strict sequence: Thread keyring first, followed by the Process keyring, then the Session keyring, and finally the User Session keyring. If the target key is located and valid, its serial number is returned immediately to user-space.

If the key is missing from all keyrings in the search path, the kernel allocates an uninstantiated key object, marks it with an uninstantiated state flag, and inserts it into the target keyring. This prevents duplicate upcalls from being launched concurrently for the same missing key. The kernel then triggers a user-mode helper process by invoking call_usermodehelper to launch the user-space daemon /sbin/request-key.

```
+-------------------------------------------------------------------------+
|                        sys_request_key Syscall                          |
+-------------------------------------------------------------------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
|                   Search Process Keyring Hierarchy                      |
|      (Thread Keyring -> Process Keyring -> Session Keyring)             |
+-------------------------------------------------------------------------+
                                     |
                  +------------------+------------------+
                  |                                     |
          [ Key Found ]                         [ Key Missing ]
                  |                                     |
                  v                                     v
+----------------------------------+   +----------------------------------+
| Validate Permissions & Expiry    |   | Allocate Uninstantiated Key      |
+----------------------------------+   +----------------------------------+
                  |                                     |
                  v                                     v
+----------------------------------+   +----------------------------------+
| Return key_serial_t to Caller    |   | Invoke call_usermodehelper       |
+----------------------------------+   | (/sbin/request-key binary)       |
                                       +----------------------------------+
                                                        |
                                                        v
                                       +----------------------------------+
                                       | Helper Reads Callout & Fetch     |
                                       | Secret from Remote Auth / KMS    |
                                       +----------------------------------+
                                                        |
                                                        v
                                       +----------------------------------+
                                       | Issue keyctl_instantiate()       |
                                       | Sets Payload & Unblocks Caller   |
                                       +----------------------------------+
```

When /sbin/request-key runs, the kernel passes special parameters on its command line, including the operation verb, the serial number of the uninstantiated key, the UID and GID of the requesting process, and the serial number of an authorization key created specifically for the upcall session. The authorization key contains context about the requesting process, allowing the helper daemon to temporarily assume the requesting process's keyring access rights.

Using configuration rules in /etc/request-key.conf or /etc/request-key.d/, the daemon routes the request to specialized user-space tools, such as key managers, identity providers, or Kerberos ticket fetchers. The helper program retrieves the necessary secret credentials from hardware tokens, network KMS services, or local encrypted storage, and then issues a keyctl_instantiate system call containing the secret payload.

Inside the kernel, keyctl_instantiate populates the target key's payload, clears the uninstantiated flag, updates the key's state to valid, and wakes up any kernel threads or user-space processes waiting on key initialization via a kernel wait queue. If the helper daemon fails or returns an error, keyctl_negate marks the key as negatively instantiated with a brief expiration timeout, caching the failure to prevent upcall storming.

### Security Subsystems, LSM Hooks, and Lifecycle Management

The keyring subsystem integrates deeply with Linux Security Modules (LSMs) like SELinux, AppArmor, and Smack to enforce mandatory access controls alongside standard discretionary permissions. Every struct key object includes a void *security pointer dedicated to LSM security blobs.

When a key is created, the kernel invokes the security_key_alloc hook, allowing the active LSM to allocate security context structures and attach SELinux security identifiers (SIDs) or AppArmor profiles to the key. Whenever a process attempts to access, link, or clear a key, the keyring core calls LSM hooks such as security_key_permission or security_key_free.

These hooks evaluate the security context of the calling process against the target key's security label. For example, under SELinux, a policy can restrict web server processes running under httpd_t from reading keys created by database processes running under mysqld_t, even if discretionary permissions (UID/GID) would otherwise permit access.

Key lifecycle management is maintained by a background kernel thread named key_gc. Keys can expire naturally through a user-configured time-to-live (TTL), or they can be explicitly revoked or unlinked via keyctl system calls. Revocation immediately zeroes out the key payload memory, marks the key state as REVOKED, and sends notifications to dependent kernel modules.

Garbage collection does not happen synchronously during unlinking to avoid blocking system calls. Instead, when a key is unlinked from its parent keyring or reaches its expiration timestamp, its reference count decrements. When the reference count reaches zero, the key is enqueued onto a workqueue processed by key_gc.

The key_gc thread periodically scans the global key registry, unlinks dead keys from assoc_array nodes, invokes the key type's destroy operation to securely erase sensitive payload allocations via memset_s or kfree_sensitive, and frees the underlying struct key allocation back to the slab cache. This guarantees that cryptographic material is scrubbed from system memory without leaving residual artifacts in freed slab pages.
