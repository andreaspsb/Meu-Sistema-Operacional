---
applyTo: 'src/**'
---

# Kernel Code Rules — `src/`

All files under `src/` are **bare-metal kernel code** targeting `riscv64gc-unknown-none-elf`. The following rules are mandatory.

## no_std / no_main

```rust
#![no_std]
#![no_main]
```

- Never `use std::*` — the standard library is not available.
- Use `core::*` for all primitive operations (e.g. `core::fmt`, `core::mem`, `core::ptr`).
- A `#[panic_handler]` must be defined in the crate root.

## unsafe Discipline

Every `unsafe` block **must** be preceded by a `// SAFETY:` comment explaining:
1. What invariant makes this sound.
2. Why no safe alternative exists.

```rust
// SAFETY: `ptr` is guaranteed non-null and properly aligned because it comes
//         from the linker symbol `__bss_start`, which the linker script places
//         at a 4-byte aligned address within the .bss section.
unsafe { core::ptr::write_volatile(ptr, 0) };
```

## RISC-V Memory-Mapped I/O

- All MMIO base addresses must be named constants, never magic numbers.

```rust
const UART0_BASE: usize = 0x1000_0000;
const PLIC_BASE:  usize = 0x0C00_0000;
const CLINT_BASE: usize = 0x0200_0000;
```

- MMIO reads/writes must use `read_volatile` / `write_volatile`.

## Inline Assembly

- Use `core::arch::asm!` for inline assembly.
- Always specify input/output/clobber constraints.
- Add a comment describing what the instruction does in the RISC-V ISA.

```rust
// Read the `stvec` CSR (Supervisor Trap-Vector Base-Address Register)
let stvec: usize;
// SAFETY: reading a CSR is always safe in S-mode.
unsafe {
    core::arch::asm!("csrr {}, stvec", out(reg) stvec);
}
```

## Linker Script Awareness

- Never assume a symbol exists at a specific address — always reference it via the linker script.
- Expose linker symbols in Rust with `extern "C"` declarations.
- Always document which linker script section each symbol belongs to.

## Heap Allocation

- No implicit heap use. All dynamic allocation must go through an allocator registered with `#[global_allocator]`.
- Document what heap allocator strategy is being used (buddy, slab, linked-list) and why.

## Interrupt Handlers

- Trap entry points must save **all** caller-saved registers before any Rust code runs.
- Use `global_asm!` for trap entry stubs to guarantee register preservation.
- The trap handler must clear the cause before returning with `sret`.

## Module Documentation

Each submodule (`arch/`, `mm/`, `proc/`, `drivers/`, `fs/`, `syscall/`, `net/`) must have a top-level comment explaining:
- Its responsibility in the OS architecture.
- Which curriculum phase introduced it.
- Key data structures it owns.
