# Meu Sistema Operacional

A complete operating system built from scratch in Rust, targeting the **RISC-V 64-bit** architecture. This repository is both a working OS project and a structured learning environment — built phase by phase, concept by concept.

## What This Is

- **Architecture:** RISC-V 64-bit (`riscv64gc-unknown-none-elf`)
- **Emulator:** QEMU `virt` machine
- **Firmware:** OpenSBI (M-mode); kernel runs in S-mode
- **Language:** Rust (`no_std` for all kernel code)
- **Goal:** A complete OS — boot → memory → processes → syscalls → filesystem → shell → networking

## Repository Structure

```
src/            # Kernel source (no_std Rust)
  arch/         # RISC-V boot, trap entry, CSR access
  mm/           # Physical allocator, Sv39 paging, heap
  proc/         # Process table, scheduler, context switch
  drivers/      # UART, PLIC, virtio block/net
  fs/           # VFS trait, filesystem drivers
  syscall/      # Syscall dispatch table
  net/          # TCP/IP networking stack
user/           # User-space programs and syscall library
docs/           # Living documentation and curriculum
  lessons/      # Per-phase lesson notes
  setup/        # Development environment guides
.github/
  agents/       # Custom Copilot agents (OS Professor)
  prompts/      # Reusable slash-command prompts
  instructions/ # File-scoped Copilot instructions
```

## Using the OS Professor Agent

This repository includes a custom **OS Professor** agent for GitHub Copilot that teaches you OS internals step by step in Portuguese (BR).

### How to activate it

1. Open the GitHub Copilot Chat panel in VS Code (`Ctrl+Alt+I`)
2. Click the agent selector and choose **OS Professor**
3. Type anything to start — try: *"o que vem a seguir?"* or *"quero começar a fase 1"*

### Slash commands available

| Command | Purpose |
|---------|---------|
| `/what-is-next` | See your progress and get oriented |
| `/start-lesson` | Begin or resume a curriculum phase |
| `/explain-concept` | Deep dive into any OS or Rust concept |
| `/debug-kernel` | Guided debug session for panics and QEMU errors |
| `/review-my-code` | Pedagogical code review with teaching commentary |

## Curriculum Overview

| Phase | Topic | Status |
|-------|-------|--------|
| 0 | Rust for Systems (`no_std`, `unsafe`, `core`) | ⬜ Not started |
| 1 | Bare Metal Boot (OpenSBI, S-mode, UART) | ⬜ Not started |
| 2 | Linker Scripts & Hardware Abstraction | ⬜ Not started |
| 3 | Interrupts & Exceptions (stvec, PLIC, timer) | ⬜ Not started |
| 4 | Memory Management (Sv39 paging, heap) | ⬜ Not started |
| 5 | Processes & Context Switch | ⬜ Not started |
| 6 | System Calls & User Mode | ⬜ Not started |
| 7 | File System (virtio-blk, VFS) | ⬜ Not started |
| 8 | Drivers & Device Tree | ⬜ Not started |
| 9 | Shell & User Applications | ⬜ Not started |
| 10 | Networking (virtio-net, TCP/IP) | ⬜ Not started |

Full details: [docs/CURRICULUM.md](docs/CURRICULUM.md)

## Setting Up the Development Environment

See [docs/setup/ENVIRONMENT.md](docs/setup/ENVIRONMENT.md) for step-by-step instructions to install:
- Rust toolchain with RISC-V target
- QEMU with RISC-V support
- Cross-compilation tools
- GDB for RISC-V debugging

## Quick Start

```bash
# Install Rust RISC-V target
rustup target add riscv64gc-unknown-none-elf

# Build the kernel (once Phase 1 is complete)
cargo build --target riscv64gc-unknown-none-elf

# Run in QEMU (once Phase 1 is complete)
qemu-system-riscv64 \
  -machine virt \
  -nographic \
  -bios default \
  -kernel target/riscv64gc-unknown-none-elf/debug/kernel
```

## References

See [docs/RESOURCES.md](docs/RESOURCES.md) for a curated list of essential references.

---

*"The best way to understand a system is to build one."*
