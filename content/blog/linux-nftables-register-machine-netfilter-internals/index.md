---
title: "Inside Linux nftables: Register Machine Architecture, Rule Bytecode, and Netfilter Hook Evaluation"
date: "2026-12-20T09:42:00.000Z"
description: "A deep technical exploration of the Linux nftables virtual machine, register architecture, payload extractions, and Netfilter hook evaluation mechanics."
---

For over two decades, packet filtering in Linux was dominated by iptables. While iptables got the job done, its underlying kernel architecture suffered from fundamental design flaws. Every single match extension was a separate C module compiled into kernel space, and every table evaluation required traversing monolithic C structures. If you wanted to match a new packet field, you had to write a brand new kernel module and recompile. The kernel matching loop was a labyrinth of hardcoded logic, leading to instruction cache misses and poor scalability when rulesets grew into thousands of entries.

nftables completely overhauled this model by taking inspiration from virtual machine design. Instead of compiling specific protocol match routines directly into the kernel, nftables implements a tiny, specialized register machine inside the Netfilter subsystem. User space tools compile declarative firewall rules into bytecode instructions. The kernel does not actually know what an IP address or a TCP port is during packet evaluation. It simply executes abstract bytecode instructions: copy N bytes from packet offset X into register Y, perform a bitwise operation on register Y, compare register Y against a value, and write a decision to the verdict register.

### Netlink Control Plane and Bytecode Compilation

The separation between user space and kernel space in nftables relies on the Netlink protocol, specifically the subsystem tag NFNL_SUBSYS_NFTABLES. When you execute an nft command in user space, the command line interface does not ship raw kernel pointers or protocol C structures down to the kernel. Instead, the user space compiler parses the syntax into an Abstract Syntax Tree, optimizes matching patterns, and lowers the syntax into a sequential array of expressions represented by struct nft_expr.

These expressions are packed into Netlink message attributes and sent over a Netlink socket. When the kernel receives these attributes, it validates the parameters, allocates memory for the rule chain, and builds an array of expression structures. Each expression in the kernel contains a pointer to an operations structure named struct nft_expr_ops. This structure defines the evaluation function pointer that the kernel execution loop calls when a packet hits the rule.

### The Kernel Register File Architecture

At the core of the nftables virtual machine sits the register file, encapsulated within struct nft_regs during evaluation. The register space is allocated on the kernel stack for each packet evaluation pass, ensuring zero allocation overhead during live traffic processing. 

The register space is structured as an array of 32-bit data words, totaling 80 bytes of working memory. Registers are referenced by index, but conceptually they are divided into two distinct logical areas. Register 0 is reserved exclusively as the verdict register, represented internally by struct nft_verdict. Registers 1 through 4 are general purpose 16-byte registers, which can also be addressed as sixteen separate 32-bit registers.

The verdict register controls the execution flow of the virtual machine and communicates the ultimate fate of the packet back to the Netfilter hook engine. A verdict can be an explicit Netfilter action like NF_ACCEPT, NF_DROP, NF_STOLEN, or NF_QUEUE. Alternatively, it can be an internal virtual machine flow control instruction. NFT_CONTINUE signals that the current rule matched and processing should proceed to the next rule. NFT_BREAK indicates that an expression within the rule failed to match, halting further expression evaluation for that rule and jumping immediately to the next rule in the chain. NFT_JUMP and NFT_GOTO allow execution to branch to another chain entirely, with NFT_JUMP pushing a return frame onto the chain stack so execution can return after the target chain finishes.

General purpose registers hold transient data extracted from the packet buffer or system context. A payload extraction expression reads raw packet header bytes directly into a register. Subsequent expressions read from that register to perform comparisons, bitwise operations, or hash table lookups. Because registers are contiguous memory blocks on the stack, passing data between expressions is virtually free, keeping data cached tightly within the CPU L1 data cache.

```mermaid
graph TD
    skb[sk_buff Packet Buffer] --> |1. Extract Header Payload| PayloadOps[nft_payload_eval]
    PayloadOps --> |2. Write Bytes| RegData[Register Space: regs.data 1..4]
    RegData --> |3. Perform Bitwise/Mask| BitwiseOps[nft_bitwise_eval]
    BitwiseOps --> |4. Compare / Set Lookup| CmpOps[nft_cmp_eval / nft_lookup_eval]
    CmpOps --> |5. Write Verdict| Reg0[Verdict Register: regs.data 0]
    Reg0 --> |6. Action Decision| HookEngine[Netfilter Hook Return Engine]
    HookEngine --> |NF_DROP / NF_ACCEPT| NetStack[Linux Network Stack]
```

### Payload Extraction and Memory Paging Mechanics

Packet headers live inside the kernel network buffer structure, struct sk_buff. One of the primary performance challenges in firewall design is accessing packet header data efficiently regardless of whether the packet memory is linear or fragmented across physical pages.

The nft_payload expression handles reading packet fields into registers. When the kernel executes nft_payload_eval, it receives a target register index, a source base header pointer, an offset, and a byte length. The payload engine supports multiple base offsets including network headers, transport headers, link layer headers, and inner headers for encapsulated packets.

If the required packet payload resides in contiguous memory inside skb->data, the kernel executes a high-speed memory copy directly from the socket buffer into the target index inside struct nft_regs. However, high-throughput network drivers often use scatter-gather I/O, allocating packet data across non-linear memory pages stored in skb_shinfo(skb)->frags.

To prevent kernel crashes when accessing non-linear buffer fragments, nft_payload_eval checks if the requested offset and length exceed skb_headlen(skb). If the payload crosses the linear boundary, the engine falls back to skb_header_pointer. This helper function extracts the scattered bytes into a temporary buffer on the stack without forcing the kernel to reallocate or linearize the entire socket buffer. Once the bytes are copied into the destination register, subsequent expressions evaluate the data without needing to know where the physical bytes originated.

### The Evaluation Loop: nft_do_chain

When a packet arrives at a Netfilter hook such as NF_INET_PRE_ROUTING or NF_INET_LOCAL_IN, Netfilter calls the entry point function nft_do_chain. This function initializes the register file on the CPU stack, sets the default verdict to NFT_CONTINUE, and enters the execution loop.

Inside nft_do_chain, the kernel iterates over an array of rule pointers contained within the target chain. Each rule consists of a header followed by an array of memory blocks holding struct nft_expr structures. The evaluation loop iterates over these expressions sequentially, invoking the specialized evaluation routine for each expression.

```c
unsigned int
nft_do_chain(struct nft_pktinfo *pkt, void *priv)
{
    const struct nft_chain *chain = priv;
    const struct nft_rule *rule;
    const struct nft_expr *expr, *last;
    struct nft_regs regs;
    unsigned int stackptr = 0;
    struct nft_jumpstack jumpstack[NFT_JUMP_STACK_SIZE];

    regs.verdict.code = NFT_CONTINUE;
    
do_chain:
    nft_rule_for_each_trace(rule, chain) {
        nft_expr_for_each(expr, rule) {
            expr->ops->eval(expr, &regs, pkt);
            if (regs.verdict.code != NFT_CONTINUE)
                break;
        }

        switch (regs.verdict.code) {
        case NFT_BREAK:
            regs.verdict.code = NFT_CONTINUE;
            continue;
        case NFT_CONTINUE:
            continue;
        default:
            goto set_verdict;
        }
    }

set_verdict:
    switch (regs.verdict.code & NF_VERDICT_MASK) {
    case NFT_JUMP:
        jumpstack[stackptr].chain = chain;
        jumpstack[stackptr].rule = rule;
        stackptr++;
        chain = regs.verdict.chain;
        goto do_chain;
    case NFT_GOTO:
        chain = regs.verdict.chain;
        goto do_chain;
    case NFT_RETURN:
        if (stackptr > 0) {
            stackptr--;
            chain = jumpstack[stackptr].chain;
            rule = jumpstack[stackptr].rule;
            goto do_chain;
        }
        break;
    }

    return regs.verdict.code;
}
```

The evaluation loop uses the return state inside regs.verdict.code to dictate control flow instantly. If an expression like nft_cmp_eval compares a register against a stored value and finds a mismatch, it writes NFT_BREAK to regs.verdict.code. The inner loop breaks immediately, skipping remaining expressions in that rule. The outer loop resets the verdict code to NFT_CONTINUE and moves to the next rule. This avoids unnecessary computation and allows the register machine to short-circuit rule execution as quickly as possible.

### Expression Primitives: Bitwise Operations, Comparisons, and Sets

The true power of the register machine model comes from composing simple low-level primitives to implement complex filtering logic. Rather than having custom kernel code for checking port ranges or subnet masks, nftables uses generic comparison and bitwise expressions.

The nft_cmp expression performs fast memory comparisons. It accepts a source register, an operation type such as equal, not equal, less than, or greater than, a byte length, and a reference data buffer. When nft_cmp_eval executes, it reads the data from the specified source register in struct nft_regs and compares it against the immediate value embedded inside the expression structure. If the condition fails, it sets the verdict code to NFT_BREAK.

Bitwise matching relies on nft_bitwise_eval. This expression takes a source register, a destination register, a bitmask, and an XOR mask. It reads the source register, applies a bitwise AND with the mask, applies an XOR operations to flip specific bits, and writes the transformed result to the destination register. This single expression primitive handles everything from masking IP subnet blocks to checking TCP control flags.

Sets in nftables escalate performance beyond sequential rule checking. In iptables, matching a packet against thousands of IP addresses required linear evaluation through thousands of rules, producing O(N) algorithmic complexity. In nftables, sets are first-class kernel primitives integrated directly into the register machine via nft_lookup.

When nft_lookup_eval executes, it reads a lookup key from a source register and passes it to an underlying set container engine. The kernel supports multiple set implementations behind a generic interface. For exact matches like isolated IP addresses or port numbers, it uses open-addressing or chained hash tables providing O(1) lookup times. For range matching like CIDR blocks or port ranges, it uses red-black trees providing O(log N) lookup times.

If the key exists within the set, the set lookup expression can optionally load associated stateful data or a target verdict directly into a destination register. This enables dynamic map constructs where a single rule performs an O(1) hash table lookup on an incoming packet IP address and instantly retrieves a specific destination NAT IP address or jump chain target.

### Register Locality and CPU Instruction Cache Performance

The register machine model dramatically improves CPU instruction cache utilization compared to legacy firewall architectures. In legacy architectures, evaluating a complex ruleset required jumping through dozens of different C function pointers compiled across independent kernel modules. Each module execution brought unique code paths into the L1 instruction cache, thrashing cache lines under heavy traffic.

In nftables, packet processing spends almost all its time inside a tiny execution loop executing a small set of tightly optimized expression primitives: payload copy, bitwise mask, dynamic set lookup, and comparison. Because the exact same C functions execute repeatedly across different rules, the CPU instruction cache remains hot. The processor branch predictor quickly learns the loop jump targets, minimizing pipeline stalls even when evaluating massive rulesets consisting of tens of thousands of logical boundaries.

By decoupling rule definitions from kernel execution logic through a stack-based register machine, nftables transforms packet filtering into a compiled bytecode execution problem. It achieves maximum performance, minimal memory footprints, and complete flexibility without requiring a single kernel module recompile.
