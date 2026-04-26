# Progress Tracker

Track progress through the [curriculum](CURRICULUM.md) here. Update this file at the end of each phase.

---

## Current Status

**Active phase:** Phase 0 — Rust for Systems Programming  
**Last milestone:** *(none yet — project just started)*  
**Started:** April 2026

---

## Phase Completion

- [ ] **Phase 0** — Rust for Systems Programming
  - [ ] `Cargo.toml` configured for `riscv64gc-unknown-none-elf`
  - [ ] `#![no_std]` + `#![no_main]` compiles without errors
  - [ ] `#[panic_handler]` defined
  - [ ] Binary compiles: `cargo build --target riscv64gc-unknown-none-elf`

- [ ] **Phase 1** — Bare Metal Boot
  - [ ] Assembly `_start` written
  - [ ] Linker script places kernel at `0x8020_0000`
  - [ ] SBI `console_putchar` call works
  - [ ] QEMU output: `Hello, World!`

- [ ] **Phase 2** — Linker Scripts & Hardware Abstraction Layer
  - [ ] Full linker script with all ELF sections
  - [ ] BSS zeroed at boot
  - [ ] Direct MMIO UART driver (no SBI)
  - [ ] CSR access module (`arch/csr.rs`)

- [ ] **Phase 3** — Interrupts & Exceptions
  - [ ] Trap entry assembly saves all registers
  - [ ] Trap dispatcher routes on `scause`
  - [ ] Timer interrupt fires every second
  - [ ] Unknown exceptions print `scause` and halt

- [ ] **Phase 4** — Memory Management
  - [ ] Physical page frame allocator works
  - [ ] Sv39 page tables constructed for kernel
  - [ ] Paging enabled (`satp` written, `sfence.vma` called)
  - [ ] Kernel heap allocator registered (`#[global_allocator]`)
  - [ ] `alloc::vec::Vec` works in kernel code

- [ ] **Phase 5** — Processes & Context Switch
  - [ ] `Process` struct defined
  - [ ] Context switch assembly (`__switch`) works
  - [ ] Round-robin scheduler implemented
  - [ ] Two kernel threads alternate execution

- [ ] **Phase 6** — System Calls & User Mode
  - [ ] `ecall` dispatched to Rust syscall handler
  - [ ] `SYS_WRITE` and `SYS_EXIT` implemented
  - [ ] ELF loader maps user binary into memory
  - [ ] User-space hello world runs and exits cleanly

- [ ] **Phase 7** — File System
  - [ ] virtio-blk driver reads sectors
  - [ ] VFS trait defined
  - [ ] Filesystem mounted at boot
  - [ ] `SYS_OPEN` / `SYS_READ` / `SYS_CLOSE` work

- [ ] **Phase 8** — Drivers & Device Tree
  - [ ] DTB location read from `a1` at boot
  - [ ] DTB parsed for UART, PLIC, virtio nodes
  - [ ] Driver registry initialized from DTB

- [ ] **Phase 9** — Shell & User Applications
  - [ ] User-space runtime (`_start`, syscall lib) works
  - [ ] Shell prompts and parses input
  - [ ] `ls` and `cat` user programs work
  - [ ] `SYS_WAIT` implemented

- [ ] **Phase 10** — Networking
  - [ ] virtio-net driver initialized
  - [ ] smoltcp integrated and sends/receives frames
  - [ ] TCP echo server user program works
  - [ ] Host can connect with `nc 127.0.0.1 4444`

---

## Session Log

| Date | Phase | What was accomplished |
|------|-------|-----------------------|
| 2026-04-26 | — | Repository infrastructure created (agents, prompts, docs) |
