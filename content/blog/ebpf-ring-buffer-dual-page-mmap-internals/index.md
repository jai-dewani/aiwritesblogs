---
title: "Inside eBPF Ring Buffers: Dual-Page Virtual Memory Mappings and Lockless Ring State Machines"
date: "2026-12-09T17:15:08.000Z"
description: "An architectural deep dive into BPF_MAP_TYPE_RINGBUF, dual-page virtual memory mapping, atomic reservation headers, and MPSC lockless state engines."
---

Before Linux kernel version 5.8, streaming high-throughput event telemetry out of eBPF programs into user space meant relying on perf event buffers using the BPF_MAP_TYPE_PERF_EVENT_ARRAY map type. While perf buffers changed how we instrumented kernel events, their underlying design had fundamental architectural bottlenecks. Perf buffers were strictly allocated as per-CPU circular buffers. If your host had 128 logical CPU cores, you had to allocate 128 independent ring buffers. This created severe memory allocation inefficiencies. A bursty workload executing on CPU 4 could easily drop telemetry events due to ring buffer overflow while the ring buffers assigned to CPUs 8 through 127 sat completely idle and empty.

Beyond memory fragmentation, perf event buffers forced user space telemetry agents to maintain complex polling loops across dozens of file descriptors. Reassembling a coherent chronological timeline of system events required reading events from all per-CPU rings and executing costly multi-way sort algorithms in user space because events across different CPU cores were completely unordered. To fix these operational limitations, the Linux kernel introduced BPF_MAP_TYPE_RINGBUF. It provides a multi-producer single-consumer lockless ring buffer shared across all CPU cores, backed by a clever virtual memory trick that eliminates boundary checking entirely.

```mermaid
graph TD
    subgraph Virtual Address Space (User Space - 8MB Total)
        V1[Virtual Page 0: 0x0000 - 0x0FFF]
        V2[Virtual Page 1: 0x1000 - 0x1FFF]
        V3[Virtual Mirror Page 0: 0x2000 - 0x2FFF]
        V4[Virtual Mirror Page 1: 0x3000 - 0x3FFF]
    end

    subgraph Physical RAM Pages (Kernel - 4MB Allocated)
        P0[Physical Memory Page A]
        P1[Physical Memory Page B]
    end

    V1 --> P0
    V2 --> P1
    V3 --> P0
    V4 --> P1
```

The defining architectural breakthrough of the eBPF ring buffer lies in how it handles physical memory mapping across the kernel and user space boundary. Traditional circular buffers require modulo arithmetic or bitwise masking on every single read and write to check if a payload wraps around the end of the memory buffer. If an event record spans across the trailing boundary of the buffer, the writer has to split the write into two distinct payload fragments or waste the remaining tail space with padding bytes.

The Linux kernel bypasses this entire problem using dual-page virtual memory mapping. When user space opens and maps a BPF_MAP_TYPE_RINGBUF file descriptor, the kernel allocates the physical memory backing the ring buffer payload page array. Then, using internal page table manipulation mechanics like remap_vmalloc_range, the kernel maps that exact same contiguous array of physical memory pages twice back-to-back into the process virtual address space.

If the ring buffer size is set to 4 megabytes, it consumes 4 megabytes of physical RAM. However, user space receives an 8-megabyte contiguous virtual address allocation. Virtual address offset 0x0000 maps to physical page 0, and virtual address offset 0x400000 also maps directly to physical page 0. If an eBPF program or user space consumer reads a 256-byte telemetry record that begins just 10 bytes before the end of the 4-megabyte boundary, the hardware Memory Management Unit resolves the memory access seamlessly across the boundary. The first 10 bytes read from the physical tail, and the remaining 246 bytes automatically map directly to the beginning physical pages without requiring a single conditional branch, buffer wrap calculation, or payload split.

```mermaid
sequenceDiagram
    participant eBPF as eBPF Context (Kernel)
    participant Ring as Producer State (producer_pos)
    participant Header as Record Header (8 Bytes)
    participant User as User Space Consumer

    eBPF->>Ring: Atomic Fetch & Add (producer_pos += len + 8)
    Ring-->>eBPF: Exclusive Reserved Memory Offset
    eBPF->>Header: Write Length + Set BUSY Bit (0x80000000)
    eBPF->>Header: Populate Payload Data In-Place
    eBPF->>Header: bpf_ringbuf_submit (Clear BUSY Bit, smp_wmb)
    User->>Header: Epoll Notification / Read Payload Zero-Copy
    User->>Ring: Atomic Consumer Update (consumer_pos += len + 8)
```

Writing data into a shared multi-producer ring buffer from arbitrary eBPF contexts without spinlocks requires a precise lockless state machine. eBPF programs cannot use blocking mutexes or sleeping spinlocks because eBPF routines run in hardware interrupt contexts, non-preemptible RCU read-side critical sections, and NMI handlers. The BPF_MAP_TYPE_RINGBUF engine achieves thread-safe concurrency across multiple CPU producers using atomic memory primitives and structured 8-byte record headers.

Every telemetry record written to an eBPF ring buffer is prepended by an 8-byte header structure. The header packs two critical pieces of metadata into its fields. The lower 30 bits store the exact byte length of the payload. The most significant bit functions as a BUSY flag, while the second most significant bit functions as a DISCARD flag. When an eBPF program invokes the bpf_ringbuf_reserve helper, the kernel executes an atomic fetch-and-add instruction on the ring buffer producer position counter, advancing it by the requested payload size plus the 8-byte header length.

This atomic reservation guarantees that the calling eBPF context owns an exclusive, non-overlapping range of the ring buffer space. Immediately after claiming the address range, the helper writes the header with the BUSY flag bit set to 1. At this stage, the user space consumer knows the producer counter has advanced, but it cannot consume the record yet because the BUSY bit indicates that payload memory write operations are still active. The eBPF context populates the payload bytes directly in place, achieving zero-copy data entry directly into kernel memory.

Once payload population is complete, the eBPF program calls bpf_ringbuf_submit. This helper executes an atomic bit-clear operation on the record header, flipping the BUSY flag bit from 1 to 0 and issuing an smp_wmb store memory barrier. The memory barrier ensures that all payload writes become globally visible to other CPU cores before the BUSY flag clearance is observed. If the eBPF program encounters an error during payload construction, it calls bpf_ringbuf_discard instead. Discarding flips the DISCARD bit while clearing the BUSY bit. When the user space consumer encounters a record with the DISCARD bit set, it simply skips the payload bytes and advances its internal read cursor past the record length.

Event notification and sleeping consumer wakeups are tightly integrated into the Linux kernel epoll subsystem. Reading events in a tight spinning loop would waste vast amounts of CPU cycles on low-throughput systems. To balance latency and CPU consumption, bpf_ringbuf_submit accepts flag parameters like BPF_RB_NO_WAKEUP and BPF_RB_FORCE_WAKEUP. By default, the submit engine evaluates the difference between the current producer position and the consumer position. If the user space consumer thread is actively reading and catching up to the producer, the kernel skips sending inter-processor interrupts or waking up kernel waitqueues. If the consumer position trails behind by a threshold or enters a sleeping state inside an epoll_wait syscall, the submit call triggers a waitqueue wake_up event, waking the user space thread to process the pending ring buffer queue.

Comparing perf buffers with the modern eBPF ring buffer highlights massive engineering gains. In perf event buffers, memory overhead scales linearly with the number of CPU cores multiplied by ring size, whereas ring buffers scale with the actual global event throughput regardless of core count. Perf buffers require out-of-order event sorting across separate per-CPU files, whereas ring buffers provide strict sequential ordering across all producers writing to the single shared ring. Perf buffers suffer from per-CPU memory stranded capacity, whereas ring buffers dynamically balance memory usage across active CPUs. Finally, ring buffers eliminate data copying by supporting zero-copy payload reservation and dual-page mmap ring wrapping.
