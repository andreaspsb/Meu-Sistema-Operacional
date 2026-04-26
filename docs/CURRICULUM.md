# Curriculum — RISC-V OS in Rust

A complete, progressive curriculum for building a RISC-V operating system from scratch in Rust. Each phase introduces new OS concepts and Rust patterns, resulting in a working, runnable system at the end of every phase.

---

## How to Use This Curriculum

1. Check your current position in [PROGRESS.md](PROGRESS.md).
2. Read the phase objectives below before starting.
3. Use the **OS Professor** agent in VS Code Copilot Chat to guide you through each phase.
4. Each phase produces a lesson document in `docs/lessons/phaseN/` after completion.

---

## Phase 0 — Rust for Systems Programming

**Goal:** Get comfortable writing Rust without the standard library — the foundation for all kernel code.

### Learning Objectives
- Understand what `#![no_std]` means and why a kernel cannot use `std`
- Write a `#[panic_handler]` manually
- Use `core::` primitives: `core::fmt`, `core::mem`, `core::ptr`, `core::slice`
- Understand ownership and borrowing in a context with no GC and no OS safety net
- Write and reason about `unsafe` blocks with `// SAFETY:` justifications
- Configure `Cargo.toml` for a bare-metal RISC-V target

### Key Rust Concepts
- `no_std` / `no_main`
- `extern "C"` / `global_asm!`
- Raw pointers (`*const T`, `*mut T`)
- `unsafe` and when it is legitimate
- `core::fmt::Write` trait (manual formatting without `println!`)

### Deliverable
A freestanding Rust binary (`kernel`) that:
1. Compiles with `cargo build --target riscv64gc-unknown-none-elf`
2. Has no dependencies on `std` or OS services
3. Defines a `#[panic_handler]` that loops forever

### Lesson Notes
→ `docs/lessons/phase0/`

---

## Phase 1 — Bare Metal Boot

**Goal:** Boot a RISC-V kernel under QEMU and print "Hello, World!" through the UART.

### Learning Objectives
- Understand the RISC-V boot sequence: ROM → OpenSBI (M-mode) → kernel (S-mode)
- Understand what OpenSBI provides (SBI interface) and how to call it from S-mode
- Write an assembly boot stub (`_start`) that sets up the stack and jumps to Rust
- Use the SBI console call to print characters
- Understand QEMU's `virt` machine and its memory map

### Key Concepts
- Privilege levels: M-mode, S-mode, U-mode
- OpenSBI: firmware that sits in M-mode and provides services via `ecall`
- SBI call convention: `a7` = EID, `a6` = FID, `a0–a5` = arguments
- UART: Universal Asynchronous Receiver/Transmitter (serial console)
- Linker script basics: placing `.text` at the correct physical address (`0x8020_0000`)

### Key Files
- `src/arch/boot.s` — assembly entry point (`_start`)
- `src/arch/sbi.rs` — SBI call wrappers
- `src/main.rs` — kernel entry point (`kmain`)
- `kernel.ld` — linker script

### Deliverable
QEMU output:
```
Hello, World!
```

### Lesson Notes
→ `docs/lessons/phase1/`

---

## Phase 2 — Linker Scripts & Hardware Abstraction Layer

**Goal:** Build a proper linker script and a clean HAL (Hardware Abstraction Layer) for MMIO devices.

### Learning Objectives
- Write a complete linker script defining `.text`, `.rodata`, `.data`, `.bss` sections
- Clear the BSS section at boot (why it must be zeroed)
- Access UART directly via MMIO (`0x1000_0000`) without going through SBI
- Understand how ELF section layout affects kernel behavior
- Organize RISC-V CSR access into a clean `arch/csr.rs` module

### Key Concepts
- ELF sections and their purpose (`.text` = code, `.rodata` = constants, `.bss` = zero-init data)
- Memory-mapped I/O: how hardware registers appear as memory addresses
- `read_volatile` / `write_volatile`: why the compiler must not optimize MMIO away
- Linker symbols: exposing `__bss_start`, `__bss_end` to Rust

### Key Files
- `kernel.ld` — extended linker script
- `src/arch/csr.rs` — CSR read/write macros
- `src/drivers/uart.rs` — direct MMIO UART driver
- `src/arch/boot.s` — BSS zeroing added to `_start`

### Deliverable
UART driver using direct MMIO (no SBI). Same "Hello, World!" output but through a real driver.

### Lesson Notes
→ `docs/lessons/phase2/`

---

## Phase 3 — Interrupts & Exceptions (Trap Handling)

**Goal:** Handle RISC-V traps (exceptions and interrupts) correctly.

### Learning Objectives
- Understand the RISC-V trap mechanism: `stvec`, `sepc`, `scause`, `stval`, `sscratch`
- Write a trap entry stub in assembly that saves all registers
- Dispatch traps in Rust based on `scause`
- Configure the PLIC (Platform-Level Interrupt Controller) to route device interrupts
- Configure the CLINT to generate periodic timer interrupts
- Implement a basic timer interrupt handler

### Key Concepts
- Synchronous exceptions vs asynchronous interrupts
- The trap frame: saving/restoring all general-purpose registers + CSRs
- `stvec` modes: Direct vs Vectored
- `scause` encoding: interrupt bit (MSB) + exception code
- PLIC: prioritizes and routes external interrupts to a hart
- CLINT: generates machine-mode timer and software interrupts

### Key Files
- `src/arch/trap.s` — trap entry assembly (saves all registers)
- `src/arch/trap.rs` — Rust trap dispatcher
- `src/drivers/plic.rs` — PLIC driver
- `src/drivers/clint.rs` — CLINT / timer driver

### Deliverable
Kernel prints a message every second (timer interrupt) and handles unknown exceptions gracefully (prints `scause` and halts).

### Lesson Notes
→ `docs/lessons/phase3/`

---

## Phase 4 — Memory Management

**Goal:** Implement virtual memory using RISC-V Sv39 paging.

### Learning Objectives
- Understand physical vs virtual memory and why we need the distinction
- Implement a physical page frame allocator (bitmap or linked-list free list)
- Understand Sv39: 3-level page table, 39-bit virtual address, 4 KiB pages
- Build page table structures and map the kernel into virtual memory
- Enable paging by writing to the `satp` CSR
- Implement a kernel heap allocator using `linked_list_allocator` or a custom slab allocator
- Register it with `#[global_allocator]` to enable `alloc::*`

### Key Concepts
- Physical Page Frame (PPF) allocation
- Page Table Entries (PTEs): V, R, W, X, U, G, A, D bits
- `satp` CSR: MODE (Sv39), ASID, PPN (root page table physical page number)
- TLB: Translation Lookaside Buffer — why `sfence.vma` is needed
- Identity mapping vs higher-half kernel mapping
- Heap allocator: managing variable-size kernel allocations

### Key Files
- `src/mm/page.rs` — physical page allocator
- `src/mm/paging.rs` — Sv39 page table implementation
- `src/mm/heap.rs` — kernel heap allocator
- `src/mm/mod.rs` — memory subsystem initialization

### Deliverable
Kernel boots with virtual memory enabled. `kmalloc`/`kfree` work. Kernel uses virtual addresses for all data after boot.

### Lesson Notes
→ `docs/lessons/phase4/`

---

## Phase 5 — Processes & Context Switch

**Goal:** Create and switch between multiple kernel threads (processes without user space yet).

### Learning Objectives
- Define a `Process` struct (PID, state, kernel stack, saved register file)
- Implement context switching: saving and restoring all callee-saved registers
- Write a simple round-robin scheduler
- Understand the kernel stack layout during a context switch
- Use the timer interrupt (Phase 3) to trigger preemptive scheduling

### Key Concepts
- Process states: Running, Ready, Blocked, Dead
- Context switch: saving `ra`, `sp`, `s0–s11` (callee-saved RISC-V registers)
- Kernel stack: one per process, used during trap handling
- Scheduler: policy for picking the next process to run
- Preemption: using the timer interrupt to force a context switch

### Key Files
- `src/proc/process.rs` — Process struct and lifecycle
- `src/proc/scheduler.rs` — round-robin scheduler
- `src/proc/context.s` — context switch assembly (`__switch`)
- `src/proc/mod.rs` — process subsystem initialization

### Deliverable
Two kernel threads printing alternating messages — demonstrating preemptive context switching.

### Lesson Notes
→ `docs/lessons/phase5/`

---

## Phase 6 — System Calls & User Mode

**Goal:** Transition to user mode and implement the system call interface.

### Learning Objectives
- Understand U-mode vs S-mode: what the CPU enforces at each privilege level
- Load an ELF binary into memory and jump to its entry point in U-mode
- Handle `ecall` from U-mode: dispatch to syscall handlers
- Implement the first syscalls: `SYS_WRITE`, `SYS_EXIT`
- Set up user stack and pass `argc`/`argv`
- Implement `fork` and `exec` (or a simplified `spawn`)

### Key Concepts
- `ecall`: the RISC-V instruction that transitions from U-mode to S-mode
- Syscall ABI: `a7` = number, `a0–a5` = args, `a0` = return value
- ELF loading: parsing program headers, mapping segments into user virtual memory
- User stack: layout of initial stack frame (`argc`, `argv`, environment)
- Address space isolation: each process has its own page table root

### Key Files
- `src/syscall/mod.rs` — syscall dispatch table
- `src/syscall/io.rs` — `SYS_WRITE`, `SYS_READ`
- `src/syscall/proc.rs` — `SYS_FORK`, `SYS_EXEC`, `SYS_EXIT`
- `src/proc/elf.rs` — ELF loader
- `user/src/lib.rs` — user-space syscall library

### Deliverable
A minimal user-space program (`user/hello/main.rs`) that calls `SYS_WRITE` to print "Hello from user space!" and `SYS_EXIT` to terminate cleanly.

### Lesson Notes
→ `docs/lessons/phase6/`

---

## Phase 7 — File System

**Goal:** Mount a filesystem and read files from a virtual block device.

### Learning Objectives
- Understand the VFS (Virtual File System) abstraction
- Implement a virtio block device driver (QEMU provides one automatically)
- Implement a simple filesystem (a custom flat FS, or FAT16, or a minimal ext2 reader)
- Implement VFS operations: `open`, `read`, `close`, `readdir`
- Mount the filesystem during boot
- Wire filesystem syscalls (`SYS_OPEN`, `SYS_READ`, `SYS_CLOSE`)

### Key Concepts
- Block device: storage as fixed-size blocks (512B or 4096B)
- virtio: a paravirtual I/O interface — QEMU's preferred device model
- VFS: a trait-based abstraction that decouples the kernel from specific filesystem formats
- Inode: the data structure representing a file or directory (metadata + data block pointers)
- Buffer cache: caching disk blocks in memory for performance

### Key Files
- `src/drivers/virtio_blk.rs` — virtio block driver
- `src/fs/vfs.rs` — VFS trait definitions
- `src/fs/simplefs.rs` (or `ext2.rs`) — filesystem implementation
- `src/fs/mod.rs` — filesystem registration and mount table

### Deliverable
A QEMU disk image is mounted at boot. The kernel can open and read a file, printing its contents to the UART.

### Lesson Notes
→ `docs/lessons/phase7/`

---

## Phase 8 — Drivers & Device Tree

**Goal:** Discover hardware automatically using the RISC-V Device Tree Blob (DTB).

### Learning Objectives
- Understand what a Device Tree is and why embedded/RISC-V systems use it
- Parse the DTB passed by OpenSBI at boot
- Build a driver registry: map compatible strings to driver init functions
- Refactor existing drivers (UART, PLIC, virtio) to be discovered from the DTB
- Handle multiple devices of the same type

### Key Concepts
- Device Tree Blob (DTB): a binary description of hardware passed by firmware
- `compatible` property: how a node announces which driver handles it
- FDT (Flattened Device Tree): the binary format; `fdt` crate for parsing
- MMIO regions: getting base addresses and sizes from DTB nodes instead of hardcoding

### Key Files
- `src/arch/dtb.rs` — DTB location discovery (passed in `a1` by OpenSBI)
- `src/drivers/registry.rs` — driver registration and dispatch
- `src/drivers/mod.rs` — refactored driver init using DTB data

### Deliverable
All drivers (UART, PLIC, virtio) discovered from the DTB. Adding a new device to QEMU automatically initializes its driver.

### Lesson Notes
→ `docs/lessons/phase8/`

---

## Phase 9 — Shell & User Applications

**Goal:** Build a usable interactive shell running entirely in user mode.

### Learning Objectives
- Implement a minimal user-space runtime (`_start`, `exit`, `write`, `read`)
- Implement `SYS_GETLINE` or use `SYS_READ` on stdin for interactive input
- Implement `SYS_EXEC` to launch programs by name
- Build a basic shell: prompt, command parsing, built-in commands (`ls`, `cat`, `echo`, `exit`)
- Implement `SYS_WAIT` so the shell can wait for child processes
- Create at least two user programs (`ls`, `cat`) as separate ELF binaries

### Key Concepts
- POSIX-like process model: fork, exec, wait
- File descriptor table: stdin (0), stdout (1), stderr (2)
- Shell parsing: tokenizing a line into command + arguments
- Path resolution: looking up executables in the filesystem

### Key Files
- `user/src/runtime.s` — `_start`, stack setup, call `main`, call `sys_exit`
- `user/src/lib.rs` — syscall wrappers, basic I/O helpers
- `user/shell/main.rs` — interactive shell
- `user/ls/main.rs` — list directory contents
- `user/cat/main.rs` — print file contents

### Deliverable
An interactive shell session in QEMU where the student can type `ls`, `cat README`, and `exit`.

### Lesson Notes
→ `docs/lessons/phase9/`

---

## Phase 10 — Networking

**Goal:** Send and receive TCP packets over a virtual network interface.

### Learning Objectives
- Implement a virtio-net driver
- Understand the Ethernet frame / IP / TCP protocol stack layers
- Use the `smoltcp` crate for the TCP/IP stack (allowed as an external dependency here)
- Implement `SYS_SOCKET`, `SYS_CONNECT`, `SYS_SEND`, `SYS_RECV` syscalls
- Write a user-space echo server that responds to TCP connections from the host

### Key Concepts
- virtio-net: paravirtual Ethernet card provided by QEMU
- Network stack layers: Ethernet → ARP → IP → TCP
- smoltcp: a `no_std`-compatible embedded TCP/IP stack in Rust
- QEMU user-mode networking: `slirp` — lets the guest reach the host network

### Key Files
- `src/drivers/virtio_net.rs` — virtio network driver
- `src/net/mod.rs` — network subsystem, smoltcp integration
- `src/syscall/net.rs` — socket syscalls
- `user/echo_server/main.rs` — TCP echo server

### Deliverable
Run `echo_server` in the guest shell. From the host, `nc 127.0.0.1 4444` connects to the kernel's TCP stack and echoes back whatever is typed.

### Lesson Notes
→ `docs/lessons/phase10/`

---

## Bonus Phases (Optional)

These phases are not part of the core curriculum but are natural extensions:

| Bonus | Topic |
|-------|-------|
| B1 | SMP / Multi-core (multiple RISC-V harts, spinlocks, per-CPU state) |
| B2 | Signals (`SIGKILL`, `SIGTERM`, signal handlers in user space) |
| B3 | Copy-on-Write Fork (lazy page copying for efficient `fork`) |
| B4 | Real Hardware (boot on a HiFive Unmatched or similar RISC-V board) |
| B5 | Dynamic Linking (shared libraries, GOT/PLT) |
