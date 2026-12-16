---
title: "Inside Linux Kprobes and Uprobes: Breakpoint Traps, Instruction Emulation, and Out-Of-Line Execution"
date: "2026-12-16T14:47:21.000Z"
description: "A deep dive into how the Linux kernel dynamically instruments arbitrary instruction addresses at runtime using breakpoint traps, instruction text-poking, out-of-line execution slots, and uprobe memory page hijacking."
---

Tracing kernel functions and user space binaries without restarting a process or recompiling code with specialized flags is one of the most powerful capabilities of modern Linux systems engineering. While tools like ftrace rely on compiler assistance like the -pg flag to insert Five-Byte NOPs at function prologues, systems often require observing arbitrary instruction addresses in un-instrumented code. This capability is powered by Kprobes for kernel space and Uprobes for user space.

These subsystems allow low-overhead runtime inspection of live systems by dynamically overwriting executable instructions with CPU breakpoint traps, capturing CPU registers, executing the original instruction out of line, and resuming target thread execution seamlessly. Understanding the mechanics behind dynamic tracing requires diving into x86_64 CPU exception handling, instruction set decoding, text patching concurrency safety, and virtual memory page management.

```mermaid
flowchart TD
    A[Target Code Stream: push rbp; mov rbp, rsp; sub rsp, 0x20] --> B[Register Kprobe at Target Address]
    B --> C[Verify Instruction Boundary & Save Original Instruction Byte 0x55]
    C --> D[Text Poke: Write INT 3 0xCC Byte at Target Address]
    D --> E[CPU Executes Code Stream & Hits INT 3]
    E --> F[CPU Triggers Vector 3 Exception Interrupt]
    F --> G[Kernel Interrupt Handler: do_int3]
    G --> H[Lookup struct kprobe in kprobe_table]
    H --> I[Execute Kprobe Pre-Handler]
    I --> J[Set Instruction Pointer to Out-Of-Line Insn Slot]
    J --> K[Single-Step Execute Original Instruction in Slot]
    K --> L[Single-Step Debug Exception Trapped: do_debug]
    L --> M[Execute Kprobe Post-Handler]
    M --> N[Resume Execution at Target Address + 1]
```

To instrument an arbitrary instruction inside the kernel, Kprobes replaces the first byte of the target instruction with a single-byte breakpoint opcode. On x86_64, this byte is 0xCC, which represents the INT 3 software interrupt instruction. On ARM64, this corresponds to the BRK instruction encoding.

Before modifying memory, Kprobes must validate the target address. On architectures with variable-length instructions like x86_64, placing a breakpoint in the middle of a multi-byte instruction corrupts instruction decoding and causes an invalid opcode exception when execution hits the misaligned byte. The kernel uses an internal instruction decoder to scan from the function entry point down to the probe site, confirming that the probe target aligns perfectly with a valid opcode boundary.

Once validated, the kernel saves the target instruction original byte into a struct kprobe instance. Modifying executable kernel memory is non-trivial because kernel text pages are marked read-only via page table entry flags to prevent security exploits. The kernel circumvents read-only enforcement using text_poke_bp. This function updates page table permissions temporarily or maps the target physical frame into a writable kernel virtual memory alias, writes the breakpoint byte, flushes the CPU instruction cache, and synchronizes memory across all active CPU cores.

Concurrent execution adds significant complexity. If another CPU core attempts to execute the instruction while a multi-byte patch is partially written, that core will execute a corrupted instruction stream and crash. Because INT 3 is a single-byte instruction, writing 0xCC is inherently atomic at the byte access level on x86 memory buses. The text_poke_bp routine writes the single 0xCC byte, issues an Inter-Processor Interrupt to force cross-core serialization, and ensures all CPU instruction pipelines flush their speculative prefetch queues.

When any CPU core hits the patched 0xCC byte during execution, the hardware immediately halts standard pipeline processing and generates an interrupt vector 3 exception. The CPU hardware automatically pushes the current register state, including the instruction pointer, stack pointer, and status flags, onto the current thread kernel stack, switching execution context to the kernel exception handler do_int3.

```mermaid
sequenceDiagram
    autonumber
    participant TargetTask as User Task (App Thread)
    participant Kernel as Linux Kernel (uprobes)
    participant XOL as User XOL Area ([uprobes] VMA)

    TargetTask->>Kernel: Executes breakpoint instruction (0xCC) in user code
    Kernel->>Kernel: Handles breakpoint trap (do_int3)
    Kernel->>Kernel: Matches uprobe architecture state & runs uprobe pre-handlers
    Kernel->>XOL: Copies original instruction into user task's XOL slot
    Kernel->>TargetTask: Modifies regs->ip to point to XOL slot instruction
    Kernel->>TargetTask: Sets single-step hardware flag (TF) and resumes user task
    TargetTask->>TargetTask: Executes single instruction inside XOL slot
    TargetTask->>Kernel: Triggers single-step debug interrupt (do_debug)
    Kernel->>Kernel: Runs uprobe post-handlers & clears single-step flag
    Kernel->>TargetTask: Restores regs->ip to target instruction + opcode size
    TargetTask->>TargetTask: Resumes regular execution flow in user code
```

The kernel exception handler intercepts vector 3 and passes control to kprobe_int3_handler. The handler reads the instruction pointer from the saved struct pt_regs context, subtracts one byte because the CPU advances the instruction pointer past the 0xCC byte upon executing INT 3, and performs a hash map lookup in kprobe_table using the adjusted memory address as a key.

If a matching struct kprobe is found, the handler sets the current CPU kprobe execution state to KPROBE_HIT_ACTIVE. It then invokes the user-defined pre_handler callback, passing a pointer to the pt_regs structure containing the snapshot of CPU registers at the exact moment the probed instruction was encountered. The pre_handler can inspect or modify memory and CPU register values. If an eBPF program is attached to this kprobe, the kernel executes the bytecode program within this context frame.

After the pre_handler returns, the kernel must execute the original instruction that was overwritten by 0xCC. A naive implementation might momentarily replace 0xCC with the original saved byte in kernel memory, execute the instruction, and put 0xCC back. This approach introduces a catastrophic race condition. If another thread executing on a different CPU core hits that exact address while 0xCC is temporarily removed, that thread will bypass tracing completely.

To solve this multi-threading conflict, Kprobes uses Execution Out-Of-Line (XOL). During kprobe registration, the kernel allocates executable memory pages dedicated to instruction slots. Kprobes copies the original overwritten instruction into a allocated insn_slot buffer. Instead of executing the original code stream in place, Kprobes redirects the CPU instruction pointer inside pt_regs to point to the instruction slot buffer.

Executing instructions in a different memory location creates challenges with IP-relative addressing. On x86_64 architectures, many instructions rely on RIP-relative addressing, where memory offsets are calculated relative to the current instruction pointer. For example, an instruction like MOV RAX, [RIP + 0x1234] fetches data relative to its memory location. If executed directly inside an out-of-line slot at a completely different virtual address, the offset points to invalid memory. The arch_prepare_kprobe routine decodes the instruction during probe initialization, detects RIP-relative instructions, and rewrites the displacement field inside the instruction slot buffer so that it correctly points to the original target data location.

Once the instruction pointer in pt_regs is pointed to the instruction slot buffer, Kprobes sets the Trap Flag (TF) bit inside the CPU EFLAGS register. Setting the Trap Flag forces the CPU to enter single-step debugging mode. When the kernel returns from the exception handler via the IRET instruction, the CPU resumes thread execution inside the out-of-line instruction slot, executes exactly one instruction, and immediately triggers an exception vector 1 debug interrupt (do_debug).

The do_debug handler catches the single-step exception, identifies that the current thread was running an out-of-line kprobe slot, clears the Trap Flag in EFLAGS, and executes the kprobe post_handler if one was provided. Finally, the handler modifies the instruction pointer inside pt_regs, setting it to the memory address immediately following the probed instruction in the original execution stream. The kernel issues another IRET, returning the CPU to standard execution flow without ever restoring the original byte in the main code section.

Tracing function returns requires a specialized mechanism known as Kretprobes. A Kretprobe attaches to a function entry point to intercept its return address. When the function executes its prologue, the kretprobe_trampoline_handler intercepts the call, saves the true return address stored on the stack into a thread-local kretprobe_instance structure, and overwrites the stack return address with the address of an internal kernel assembly stub named kretprobe_trampoline.

When the probed function completes execution and executes the RET instruction, control does not return to the original caller. Control jumps to kretprobe_trampoline. This assembly stub saves CPU return register states, runs the user-defined kretprobe entry and exit callbacks, retrieves the true original return address saved inside the kretprobe_instance structure, replaces the stack target, and jumps back to the true caller execution path.

Uprobes extends dynamic breakpoint tracing into user space application binaries. While the core control flow mirrors Kprobes, tracing user space memory introduces virtual memory isolation, shared library mapping, and page permissions challenges.

When a user registers a Uprobe against an inode and offset in an executable file or shared object, the kernel does not modify the ELF file on disk. The kernel uses the inode reverse mapping infrastructure to discover every process that currently maps that executable page into its virtual address space.

Because executable pages are shared across processes via shared file mappings, writing a breakpoint byte directly into shared memory would instrument every running process on the system, breaking process isolation. To prevent this, Uprobes relies on Linux Copy-on-Write memory virtualization. When Uprobes modifies an application page to insert 0xCC, the kernel breaks the shared page mapping for that process. It allocates a new anonymous physical page frame, copies the original code content into it, writes the 0xCC breakpoint into the copy, updates the process page tables to point to the modified page, and marks the page executable.

When an application thread hits the 0xCC breakpoint in user space, the CPU switches to kernel mode and enters the do_int3 exception handler. The kernel identifies that the breakpoint address belongs to a user space virtual memory area managed by uprobes. It sets up an internal struct uprobe_task state attached to the thread task_struct.

Execution out of line for user space processes presents another architectural boundary. The kernel cannot execute user space instructions out of line using kernel memory buffers because user mode code running in CPU Ring 3 cannot execute instructions residing in kernel virtual memory pages marked with Ring 0 supervisor permissions. Uprobes solves this by allocating an Execution Out-Of-Line area directly inside the user process virtual address space. This VMA appears in process memory maps as a special region labeled [uprobes].

When a uprobe hits, the kernel copies the original instruction byte stream into an insn_slot inside the process [uprobes] VMA region, adjusts the thread user space instruction pointer inside pt_regs to point to that slot, sets the hardware Trap Flag bit, and returns the thread to Ring 3. The CPU executes the instruction inside the application own address space, hits the single-step debug trap, drops back into kernel mode via do_debug, executes uprobe post-handlers, resets the instruction pointer back to the user application original instruction stream, clears single-step mode, and resumes normal execution.

Dynamic tracing using Kprobes and Uprobes provides deep visibility into running Linux systems without compilation flags or target restarts. By combining single-byte breakpoint instructions, instruction decoding, execution out-of-line slot allocations, and hardware single-step exception vectors, the Linux kernel achieves high-precision instruction instrumentation with zero modification to on-disk binaries.
