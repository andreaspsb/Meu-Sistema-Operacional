# Essential Resources

A curated reference list for building a RISC-V OS in Rust. Organized by topic.

---

## RISC-V Architecture

| Resource | URL | Notes |
|----------|-----|-------|
| RISC-V Unprivileged ISA Spec | https://riscv.org/technical/specifications/ | The authoritative ISA reference — Chapter 2 (RV64I) is the most relevant |
| RISC-V Privileged Architecture Spec | https://riscv.org/technical/specifications/ | **Critical** — defines M/S/U modes, CSRs, traps, paging (Sv39) |
| RISC-V Reader (free textbook) | http://riscvbook.com | Accessible introduction to RISC-V ISA and assembly |
| RISC-V Assembly Reference | https://github.com/jameslzhu/riscv-card | Quick-reference card for instructions and pseudo-instructions |

---

## OS Development (RISC-V Focused)

| Resource | URL | Notes |
|----------|-----|-------|
| **Writing an OS in Rust** (Phil Oppermann) | https://os.phil-opp.com | x86_64-focused but concepts are transferable; essential reading for Phase 0–4 |
| **rCore Tutorial** | https://rcore-os.cn/rCore-Tutorial-Book-v3/ | RISC-V OS in Rust, similar to this project — great reference implementation |
| **xv6-riscv** | https://github.com/mit-pdos/xv6-riscv | MIT's teaching OS in C for RISC-V — useful for understanding correct designs |
| **OSDev Wiki** | https://wiki.osdev.org | General OS development reference; mostly x86 but architecture concepts apply |
| **RISC-V from scratch** | https://twilco.github.io/riscv-from-scratch/2019/03/10/riscv-from-scratch-1.html | Blog series on bare-metal RISC-V — covers boot, UART, CLINT |

---

## Rust for Embedded / Bare Metal

| Resource | URL | Notes |
|----------|-----|-------|
| **The Embedded Rust Book** | https://docs.rust-embedded.org/book/ | Covers `no_std`, HAL patterns, `unsafe` in embedded context |
| **The Rustonomicon** | https://doc.rust-lang.org/nomicon/ | Deep dive into `unsafe` Rust — essential for kernel code |
| **Rust Reference: Inline Assembly** | https://doc.rust-lang.org/reference/inline-assembly.html | Full reference for `asm!` and `global_asm!` register constraints |
| **core crate docs** | https://doc.rust-lang.org/core/ | `core::` API reference — your standard library in `no_std` |

---

## QEMU

| Resource | URL | Notes |
|----------|-----|-------|
| QEMU virt machine docs | https://www.qemu.org/docs/master/system/riscv/virt.html | Memory map, devices, DTB layout for the `virt` machine |
| QEMU RISC-V system emulation | https://www.qemu.org/docs/master/system/target-riscv.html | All QEMU RISC-V options and machine types |
| QEMU GDB stub | https://www.qemu.org/docs/master/system/gdb.html | How to use `-s -S` for GDB debugging |

---

## OpenSBI (Firmware)

| Resource | URL | Notes |
|----------|-----|-------|
| OpenSBI GitHub | https://github.com/riscv-software-src/opensbi | Source code and docs for the M-mode firmware we rely on |
| SBI Specification | https://github.com/riscv-non-isa/riscv-sbi-doc | Defines the SBI call convention (EID, FID, register layout) |
| SBI extension reference | https://github.com/riscv-non-isa/riscv-sbi-doc/blob/master/src/ext-legacy.adoc | Legacy console extension used in Phase 1 |

---

## Memory Management

| Resource | URL | Notes |
|----------|-----|-------|
| RISC-V Sv39 paging | RISC-V Privileged Spec §4.4 | The authoritative reference for 3-level page tables |
| OSDev: Paging | https://wiki.osdev.org/Paging | Conceptual overview (x86 but concepts apply) |
| rCore paging chapter | https://rcore-os.cn/rCore-Tutorial-Book-v3/chapter4/ | RISC-V Sv39 implementation walkthrough in Rust |

---

## Virtio Devices

| Resource | URL | Notes |
|----------|-----|-------|
| virtio spec | https://docs.oasis-open.org/virtio/virtio/v1.2/virtio-v1.2.pdf | Official spec for all virtio devices (block, net, etc.) |
| OSDev: VirtIO | https://wiki.osdev.org/Virtio | Accessible overview of the virtio protocol |

---

## Networking

| Resource | URL | Notes |
|----------|-----|-------|
| smoltcp | https://github.com/smoltcp-rs/smoltcp | The `no_std` TCP/IP stack used in Phase 10 |
| Beej's Guide to Network Programming | https://beej.us/guide/bgnet/ | Classic networking concepts reference |

---

## Inspiration Projects

| Project | URL | Language | Architecture |
|---------|-----|----------|--------------|
| rCore-OS | https://github.com/rcore-os/rCore | Rust | RISC-V |
| Tock OS | https://github.com/tock/tock | Rust | ARM/RISC-V |
| Redox OS | https://www.redox-os.org | Rust | x86_64 |
| xv6-riscv | https://github.com/mit-pdos/xv6-riscv | C | RISC-V |
