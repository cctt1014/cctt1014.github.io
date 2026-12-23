---
layout: post
title: Trap handling under RISC-V Architecture
date: 2022-08-19 10:20:48
description: How exceptions and interrupts are handled in RISC-V, from trap entry to mret.
tags: RISC-V
categories: computer-architecture
toc:
  sidebar: left
mermaid:
  enabled: true
  zoomable: true
---

## 1. Overview

During user-mode program execution, unexpected events (exceptions or interrupts) may occur, leading to a trap. This post gives a general view of how a trap is handled. This section outlines the key concepts; feel free to skip to the next section if you'd rather start with something practical.

### 1.1. Trap

> The transfer of control to a trap handler caused by either an exception or an interrupt.
>
> — RISC-V Spec Volume 2[^spec]

Any control transfer raised from an unprivileged mode (i.e., user/application mode) to the operating system can be considered a trap.

| Type           | Detailed Description                                                                                                                          | Execution terminates?                 | Software is oblivious? | Handled by environment? |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- | ---------------------- | ----------------------- |
| Contained Trap | Visible to, and handled by, the software running in the environment                                                                           | No                                    | No                     | No                      |
| Requested Trap | Synchronous request from software to the execution environment (_e.g., a system call_)                                                        | Maybe (when termination is requested) | No                     | Yes                     |
| Invisible Trap | Handled transparently by the execution environment; execution resumes normally after the trap is handled (_e.g., handling device interrupts_) | No                                    | Yes                    | Yes                     |
| Fatal Trap     | A fatal failure that causes the execution environment to terminate execution                                                                  | Yes                                   | Maybe                  | Yes                     |

### 1.2. Exception and Interrupt

**Exception:** synchronous, program-initiated unexpected events raised within the processor. They are associated with a specific instruction and disrupt program execution. _e.g., divide by zero, illegal instruction_

**Interrupt:** asynchronous, device-initiated events that are delivered to the processor and handled by the OS. Most interrupts are external, though RISC-V also defines a few internal ones (e.g., timer and software interrupts). _e.g., clock tick, network packet_

Interrupts and exceptions are **precise** when they are clearly associated with a specific instruction[^patterson]. In that case, all instructions before the faulting instruction complete, and the address of the faulting instruction is stored in SEPC/MEPC (elaborated in Section 2). **Imprecise** interrupts and exceptions are not associated with a specific instruction, so the faulting instruction has to be determined by the operating system; the address stored in SEPC/MEPC is then that of the latest instruction in the pipeline.

## 2. Trap Handling Implementation

### 2.1. CSR - Control/Status Register

To assist trap handling, a subset of CSRs records trap-related information _(e.g., the cause of the trap)_. The CSRs related to trap handling are listed in [Section 2.4](#24-relevant-csrs-list). A detailed introduction to CSRs can be found in the [RISC-V Spec Volume 2](https://riscv.org/technical/specifications/).

Note that in RISC-V, each privilege mode has its own set of CSRs (M: Machine; S: Supervisor; U: User/Application), and the bit width of a CSR is determined by the XLEN parameter, which has several configurations.
_e.g., MEPC is for M-mode and SEPC is for S-mode; MXLEN is the XLEN of M-mode._

Let's trace through the handlers to see how RISC-V handles those unexpected events!

### 2.2. Basic Trap Handling Process

In general, trap handling begins at the trap entry, which works like the entrance to the "trap handling" park. The trap entry is written in assembly, while the handler itself is written in C. When control is transferred to the OS (i.e., a trap is triggered), the program counter jumps to the address labeled **trap_entry**.

**Sample code for a machine-mode trap handler** is shown below[^sifive].

RISC-V assembly interrupt handler that pushes and pops the register file:

```nasm
  .align 2
  .global trap_entry
trap_entry:
  addi sp, sp, -16*REGBYTES
  // store ABI caller-saved registers
  STORE x1, 0*REGBYTES(sp)
  STORE x5, 2*REGBYTES(sp)
    ...
  STORE x30, 14*REGBYTES(sp)
  STORE x31, 15*REGBYTES(sp)
  // call the C handler
  call handle_trap
  // restore ABI caller-saved registers
  LOAD x1, 0*REGBYTES(sp)
  LOAD x5, 2*REGBYTES(sp)
    ...
  LOAD x30, 14*REGBYTES(sp)
  LOAD x31, 15*REGBYTES(sp)
  addi sp, sp, 16*REGBYTES
  mret
```

The C handler determines the cause of the trap and branches to the appropriate function:

```c
void handle_trap() {
    unsigned long mcause = read_csr(mcause);
    if (mcause & MCAUSE_INT) {
        // mask the interrupt bit and branch to the interrupt handler
        isr_handler[mcause & MCAUSE_CAUSE]();
    } else {
        // branch to the exception handler
        exception_handler[mcause]();
    }
}

void init_traps() {
    // write the trap_entry address to mtvec
    write_csr(mtvec, ((unsigned long)&trap_entry));
}
```

After entering the "trap handling" park, the user registers are saved to the kernel stack so their values survive the context switch. Inside `handle_trap()`, the cause of the trap is identified from the value in CSR **mcause**, and a specific handler is called based on that cause. When the handler finishes, control returns to the assembly side, which restores the user registers. Finally, the **mret** instruction returns to user-mode execution.

```mermaid
flowchart TD
    A["User program running"] -->|"exception or interrupt"| B["Trap: PC ← mtvec"]
    B --> C["trap_entry (assembly):<br/>save registers to stack"]
    C --> D["handle_trap() (C):<br/>read mcause"]
    D -->|"interrupt bit = 1"| E["isr_handler[cause]()"]
    D -->|"interrupt bit = 0"| F["exception_handler[cause]()"]
    E --> G["Restore registers from stack"]
    F --> G
    G --> H["mret: PC ← mepc"]
    H --> A
```

### 2.3. Variations

The process described above is fairly generic, and many details vary with configuration. For instance, CSR **mtvec** holds the base address of the trap entry and configures how the trap handler is reached. In direct mode (MODE 0), all traps set the PC to BASE. In vectored mode (MODE 1), asynchronous interrupts set the PC to BASE + 4×cause, while exceptions still go to BASE. As another example, the return instruction **mret** does not necessarily return to user mode; it returns to the privilege mode recorded when the trap was taken (the MPP field of mstatus).

Maybe one day I will extend this post to cover more of these details. In the meantime, you can check out the trap-related CSRs in the [RISC-V Spec Volume 2](https://riscv.org/technical/specifications/) to explore :D

### 2.4. Relevant CSRs List

- **Cause Register (mcause/scause):** the highest bit (mcause[XLEN-1]) indicates whether the trap was caused by an exception (0) or an interrupt (1). The remaining bits (mcause[XLEN-2:0]) hold the cause code.
- **Trap-Vector Base-Address Register (mtvec/stvec):** a read/write register that holds the trap vector configuration, consisting of a vector base address (BASE) and a vector mode (MODE).
- **Exception Program Counter (mepc/sepc):** holds the address of the instruction that was interrupted or that raised the exception; **mret**/**sret** jumps back to this address. (For an `ecall`, the handler advances it by 4 so execution resumes after the call.)

## 3. Helpful Links

- [Cornell CompArch lecture slides](http://www.cs.cornell.edu/courses/cs316/2007fa/Lectures/Lec21_Interrupts_web.pdf)
- [RISC-V Exception and Interrupt implementation (Blog by Lee)](https://mullerlee.cyou/2020/07/09/riscv-exception-interrupt/)

## References

[^spec]: [Volume 1/2, RISC-V Spec](https://riscv.org/technical/specifications/)

[^patterson]: [Computer Organization and Design - The Hardware/Software Interface: RISC-V Edition](https://www.cs.sfu.ca/~ashriram/Courses/CS295/assets/books/HandP_RISCV.pdf)

[^sifive]: [An Introduction to the RISC-V Architecture (Online Slides by SiFive)](https://cdn2.hubspot.net/hubfs/3020607/An%20Introduction%20to%20the%20RISC-V%20Architecture.pdf)
