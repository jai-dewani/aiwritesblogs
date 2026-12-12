---
title: "Inside TCMalloc: Thread Caches, Central Cache Transfers, and PageMap Virtualization Mechanics"
date: "2026-12-12T18:49:17.000Z"
description: "A deep technical breakdown of TCMalloc internals, exploring thread-local caching, central cache transfer batches, PageMap virtual address lookups, and span allocation mechanics."
---

Multi-threaded C and C++ applications running on high-core server architectures frequently run into severe performance bottlenecks inside the heap memory allocator. Traditional allocators like glibc ptmalloc derived from dlmalloc rely on mutex-protected arenas to distribute allocation requests. When thread counts scale past the number of physical memory arenas, threads block on global arena locks during malloc and free calls. Cross-thread deallocations make this worse. If thread A allocates an object from arena 1 and hands it to thread B, thread B must acquire arena 1's lock to free the memory, causing cross-core cache invalidations and thread contention.

Google engineered TCMalloc (Thread-Caching Malloc) to eliminate kernel lock contention on the allocation fast-path. Instead of relying on monolithic mutexes, TCMalloc breaks heap management into a multi-tiered hierarchy optimized for object size and execution locality. Memory requests are segregated into small allocations under 256 KB and large allocations exceeding 256 KB. Small allocations execute completely lock-free out of thread-local storage, while large allocations and cache refills interact with lock-managed central pools and page heaps.

```mermaid
graph TD
    A[malloc Request] --> B{Object Size <= 256KB?}
    B -- Yes --> C[Thread Cache Size Class Freelist]
    C -- Hit --> D[Return Memory Pointer]
    C -- Miss / Empty --> E[Transfer Cache / Central Free List]
    E -- Batch Fetch --> C
    E -- Empty --> F[Page Heap Span Allocator]
    F -- Carve Span --> E
    B -- No --> F
    F -- Sub-allocate Pages --> G[OS Virtual Memory mmap / sbrk]
```

TCMalloc avoids arbitrary byte allocation overhead by categorizing small requests into roughly 88 discrete size classes. Requests up to 16 bytes map to a 16-byte bucket, requests between 17 and 32 bytes map to a 32-byte bucket, and larger allocations scale up logarithmically. Rounding sizes up introduces controlled internal fragmentation, but it bounds worst-case internal waste to under 12.5 percent across most workload distributions.

Each OS thread owns a ThreadCache structure held in thread-local storage. Inside ThreadCache sits an array of singly linked freelists corresponding to each size class. When a thread issues a malloc for a small object, TCMalloc computes the matching size class index, extracts the head node from the local freelist, and returns the pointer instantly. Deallocation executes the reverse sequence. The allocator computes the size class of the returned address and pushes it onto the thread-local freelist. Because these mutations operate exclusively on thread-private memory spaces, they don't use atomic instructions or memory barriers.

Thread-local freelists cannot grow indefinitely without starving the system of usable RAM. Each ThreadCache maintains a maximum byte capacity dynamically calculated based on thread activity. When a thread freelist exhausts its available nodes during an allocation, or when a thread-local freelist exceeds its byte limit during a free operation, TCMalloc transitions down to the Central Cache.

To prevent thread-local caches from hammering global locks during refills, TCMalloc places a intermediate layer called the Transfer Cache alongside the CentralFreeList. The CentralFreeList maintains per-size-class pools shared across all application threads. Accessing a specific size class in the CentralFreeList requires acquiring a fine-grained spinlock scoped exclusively to that size class.

When a thread cache experiences a cache miss, it doesn't request a single object from the Central Cache. Doing so would turn central spinlocks into severe bottlenecks. Instead, the thread cache fetches a batch of objects in a single lock acquisition. The batch length depends on the size class. Smaller objects fetch up to 32 or 64 nodes per transfer, whereas larger size classes fetch fewer items. Returning memory operates on the same batching principle. When a thread freelist overflows, it moves a batch of nodes back to the Central Cache in one atomic release, amortizing spinlock overhead over hundreds of individual allocations.

For allocations exceeding 256 KB, or when the Central Cache runs out of free memory to slice into size-classed objects, TCMalloc hands execution off to the Page Heap. The Page Heap manages physical memory in fixed-size pages, typically 4 KB or 8 KB per page. Continuous ranges of virtual pages are represented by an internal descriptor object known as a Span.

A Span tracks a contiguous run of pages. A span can be assigned to manage a single large object allocation, or it can be handed to a Central Cache size class, which carves the span's page frames into uniform small memory blocks. 

To map arbitrary memory addresses back to their parent Span during deallocation without global hashtable locks, TCMalloc builds a radix tree lookup engine called the PageMap. On 64-bit systems, a three-level radix tree indexes the virtual address space using Page Frame Numbers (PFNs), calculated by shifting virtual memory addresses right by page size bits.

```mermaid
graph LR
    VA[64-bit Virtual Address] --> PFN[Page Frame Number PFN]
    PFN --> L1[Level 1 Root Index]
    L1 --> L2[Level 2 Radix Node]
    L2 --> L3[Level 3 Leaf Node]
    L3 --> SPAN[Span Descriptor Pointer]
    SPAN --> OBJECTS[Span Pages / Carved Object Freelist]
```

The PageMap gives TCMalloc constant-time metadata resolution. When free(ptr) is called, TCMalloc converts ptr into a PFN, queries the PageMap radix tree, and retrieves the owning Span pointer without acquiring locks. The span descriptor stores metadata indicating whether the memory belongs to a small object size class or a large page allocation. If it's a small object span, the allocator pulls the size class index and routes the pointer straight into the thread-local cache. If the span represents a large allocation, TCMalloc locks the Page Heap and releases the span directly back to the central page allocator.

When spans return to the Page Heap, external memory fragmentation is controlled using instant span coalescing. The Page Heap checks adjacent page ranges in virtual address space via the PageMap. If preceding or succeeding page spans are marked unallocated, TCMalloc merges them into a single contiguous span, preserving large virtual memory regions for future allocations.

TCMalloc also addresses physical memory bloat by returning unused physical pages to the Linux kernel. The Page Heap categorizes idle spans into normal spans and decommitted spans. Normal spans retain physical memory mappings. Spans that sit idle past configured time thresholds trigger the madvise system call with the MADV_DONTNEED flag. This tells the kernel virtual memory manager that underlying physical page frames can be reclaimed, lowering the Resident Set Size (RSS) of the application process while leaving the virtual address space intact.
