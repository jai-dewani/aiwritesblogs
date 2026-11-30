---
title: "Memory-Optimized Everything: The Internals of SQL Server Hekaton"
date: "2026-11-30T14:17:11.000Z"
description: "A deep dive into the latch-free data structures, native compilation, and optimistic concurrency mechanics of SQL Server's Hekaton engine."
---

Most database engines are still haunted by the ghosts of 1970s hardware. They are designed for a world where spinning platters were the bottleneck and RAM was a luxury. Traditional SQL Server tables live in 8KB pages and rely on a buffer pool to swap data in and out of memory. This creates a massive problem: latches. When multiple threads try to access the same page, the engine has to use internal locks called latches to prevent corruption. This contention kills scalability on modern high-core-count servers. Hekaton was the radical answer to this bottleneck. It is not just a cache. It is an entirely separate engine living inside SQL Server that treats memory as the primary storage and uses latch-free data structures to eliminate contention.

The core of Hekaton scalability is the Bw-Tree. In a normal B-Tree, if you want to update a node, you have to lock it, update the data, and maybe split the node if it's full. This locking ripples up the tree and stops other threads. The Bw-Tree avoids this by using a mapping table and delta records. Instead of overwriting a node, Hekaton creates a new tiny fragment of data called a delta record that describes the change. It then uses a Compare and Swap (CAS) operation to update a pointer in a mapping table. The physical memory of the original node never changes. This means readers never get blocked by writers and writers never block each other. They just keep appending deltas until the chain gets too long and a background thread consolidates them into a new page.

```mermaid
graph TD
    subgraph "Bw-Tree Structure"
    MappingTable[Mapping Table: Logical PID -> Physical Address]
    MappingTable -->|PID 101| Delta1[Delta Record: Insert Key 50]
    Delta1 --> Delta2[Delta Record: Delete Key 20]
    Delta2 --> BasePage[Base Page: Keys 10, 20, 30]
    end
    
    subgraph "CAS Operation"
    ThreadA[Thread A: Update PID 101]
    ThreadA -->|Compare-and-Swap| MappingTable
    end
```

Beyond data structures, Hekaton changes how transactions work. It uses an optimistic Multi-Version Concurrency Control (MVCC) model. Every row in a memory-optimized table has two special hidden timestamps: a Start-TS and an End-TS. When you insert a row, the Start-TS is set to your transaction ID. When you delete it, you do not actually remove it. You just set the End-TS. This allows the engine to keep multiple versions of a row in memory simultaneously. Transactions determine which version of a row is visible based on their own start time. There are no locks. If two transactions try to update the same row, the first one to commit wins and the second one fails with a write-conflict error. The application is expected to retry. This trade-off assumes that in a well-designed system, actual conflicts are rare compared to the constant overhead of traditional locking.

The most aggressive part of the Hekaton architecture is native compilation. Traditional SQL queries are interpreted. The engine parses the SQL, builds an execution tree, and then walks that tree for every row. This involves a lot of CPU overhead for function calls and conditional logic. Hekaton takes a stored procedure or a query and literally generates C code from it. It then invokes a C compiler to turn that into a machine-code DLL that is loaded into the SQL Server process space. When you call that procedure, you are running highly optimized assembly that interacts directly with the Hekaton data structures. There is no interpreter loop and no plan generation at runtime. It is as close to the bare metal as a database engine can get.

```mermaid
sequenceDiagram
    participant User as Developer
    participant Compiler as Hekaton Compiler
    participant CGen as C-Code Generator
    participant MSVC as C++ Compiler (cl.exe)
    participant DLL as Native DLL

    User->>Compiler: CREATE PROCEDURE WITH NATIVE_COMPILATION
    Compiler->>CGen: Convert T-SQL Logic to MAT (Intermediate)
    CGen->>MSVC: Generate C source code
    MSVC->>DLL: Compile to Machine Code DLL
    DLL->>Compiler: Load DLL into SQL Server Memory
    User->>DLL: Execute Procedure (Native Speed)
```

Logging is the final hurdle. Even though the data is in memory, it still has to be durable. If the power goes out, you cannot lose the data. Traditional engines log every single page change to a Write-Ahead Log (WAL). Hekaton optimizes this by only logging the logical transaction. It does not log the index updates because indexes in Hekaton are never persisted. When the database restarts, the engine re-reads the data from the data and delta files and rebuilds the indexes in memory from scratch. This makes the log much smaller and faster because it is only recording the fundamental changes to the data rows. It also uses multiple streams to write to the log, avoiding the single-log-device bottleneck that plagues many high-performance databases.

Working with Hekaton requires a mental shift in how you model data. You cannot just flip a switch and make everything memory-optimized. Because the engine uses a fixed amount of RAM, you have to be disciplined about what stays in memory. You also have to deal with the limitations of the native compiler which does not support every single T-SQL feature. But for high-concurrency workloads where the latch contention on the primary transaction table is the primary bottleneck, Hekaton is the only way to break through the ceiling. It is a masterclass in modern systems design that realizes the only way to move faster is to stop locking things and start trusting the CPU's ability to handle versioned state.
