---
title: "Inside the Linux Kernel XArray: Page Cache Indexing, RCU-Safe Lookups, and the End of the Radix Tree"
date: "2026-12-30T11:09:53.000Z"
description: "A deep dive into how the Linux kernel replaced the Radix Tree with XArray to manage the page cache using RCU-safe, cache-efficient indexing."
---

The Linux kernel spent decades relying on the Radix Tree to manage the massive mapping between file offsets and physical memory pages. As workloads scaled and core counts exploded, the overhead of the Radix Tree became a visible bottleneck in the performance profiles of high-ingest databases and file-heavy services. The XArray was introduced to provide a more ergonomic, cache-friendly, and RCU-safe way to manage these mappings. It isn't just a wrapper around the old code. It is a fundamental shift in how the kernel treats in-memory metadata.

A Radix Tree is essentially a multi-level array where bits of the index key determine which branch to follow at each level. If you have a 64-bit index, you are looking at a tree that can get quite deep depending on the density of the entries. XArray simplifies this by treating the entire structure as an abstract array that handles its own locking and state management. It removes the burden of manual tree traversal from the caller and replaces it with a clean interface for storing pointers.

```mermaid
graph TD
    Root[XArray Root] --> Entry0[Entry 0: Direct Pointer]
    Root --> InternalNode[Internal Node: Cache Line Aligned]
    InternalNode --> Leaf1[Leaf: Page Struct Pointer]
    InternalNode --> Leaf2[Leaf: Page Struct Pointer]
    Root --> EntryN[Entry N: Multi-Slot Entry for HugePages]
```

One of the biggest shifts with XArray is how it handles what the kernel calls exceptional entries. In the old Radix Tree days, developers had to manually handle bits in the pointer to distinguish between a real page and a special state like a shadow entry for a page that was recently evicted. XArray bakes this logic directly into the API. It uses the bottom two bits of the pointer to identify internal nodes vs user entries. If bit zero is set, the entry is internal. This allows the kernel to store small integers or state flags directly in the array slots without allocating a full object, which is a massive win for memory efficiency.

Looking at the memory layout, XArray is optimized for the CPU cache. Each node in the tree typically contains 64 slots. This is not an arbitrary number. It matches the width of a cache line on many modern architectures when using 64-bit pointers. By keeping the node size aligned with cache lines, the kernel minimizes the number of cache misses during a tree traversal. Walking the tree becomes a matter of jumping through a few well-aligned memory addresses rather than chasing pointers across random segments of RAM.

The locking model is where things get truly sophisticated. XArray is designed for high concurrency using Read-Copy-Update. This means multiple threads can read the array without taking a single lock or even an atomic operation. When a writer needs to update a slot, it creates a new version of the node and updates the pointer atomically. The old node is then freed only after all readers have finished their grace period. This allows the page cache to handle massive read pressure without the readers ever blocking the writers or each other.

```mermaid
sequenceDiagram
    participant R as Reader Thread
    participant W as Writer Thread
    participant K as Kernel RCU Cleaner
    Note over R: Enters RCU Read Section
    R->>Root: Fetch Slot Pointer
    W->>Root: Copy Node to New Memory
    W->>NewNode: Update Target Slot
    W->>Root: Atomic Pointer Swap to New Node
    Note over R: Finishes Reading from Old Node
    Note over R: Exits RCU Read Section
    K->>OldNode: Free Memory after Grace Period
```

XArray also introduces the concept of marks. These are small bitsets stored within the internal nodes of the tree. They allow the kernel to quickly find pages that are dirty or under writeback without scanning every single slot. If a mark bit is set at an internal node, it means at least one leaf in that subtree has that mark. This allows the writeback engine to skip entire branches of the tree that don't need attention. It transforms a linear scan of the page cache into a targeted traversal that only visits nodes requiring work.

Handling large pages is another area where the Radix Tree struggled. With Transparent Huge Pages or filesystem-level blocks that span multiple 4KB pages, the old system required inserting the same page into multiple slots and managing that duplication. XArray handles this with multi-index entries. A single entry can occupy a power-of-two number of slots, such as 8, 64, or 512. The API treats the entire range as a single logical entry, which drastically reduces the metadata overhead for modern systems running with massive amounts of memory and large page sizes.

The transition to XArray wasn't just a performance play. It was about cleaning up the internal API because the Radix Tree code was a nightmare to use correctly. You had to manage your own preload buffers to ensure allocations didn't happen while holding a spinlock. XArray handles this internally by providing a load-and-store style interface that manages the edge cases of memory allocation and locking for you. It's a prime example of the kernel moving toward safer, more abstract primitives that don't compromise on bare-metal performance.

The impact on the page cache is immense. When you are dealing with a database that has millions of cached pages, the efficiency of looking up an index becomes a primary factor in system latency. By moving to a structure that favors cache locality and lockless reads, the Linux kernel ensures that the page cache remains viable as we move toward machines with terabytes of memory and hundreds of cores. It's a quiet but critical piece of infrastructure that keeps the modern backend running smoothly.
