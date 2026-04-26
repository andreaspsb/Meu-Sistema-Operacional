---
applyTo: 'user/**'
---

# User-Space Code Rules — `user/`

All files under `user/` are **user-mode programs** that run under the kernel's supervision. These programs communicate with the kernel exclusively via **system calls** (the `ecall` instruction on RISC-V).

## Calling Convention & Syscall ABI

- Syscalls are invoked with `ecall` in U-mode.
- Register convention for this kernel's syscall ABI:
  - `a7` — syscall number
  - `a0`–`a5` — arguments (up to 6)
  - `a0` — return value (negative = error)
- Wrap every syscall in a typed Rust function; never raw `asm!` at call sites.

```rust
/// Write `buf` to file descriptor `fd`.
/// Returns the number of bytes written, or a negative error code.
pub fn sys_write(fd: usize, buf: &[u8]) -> isize {
    let ret: isize;
    // SAFETY: `ecall` is the only way to enter the kernel from U-mode;
    //         a0/a1/a2/a7 are the ABI-defined argument registers.
    unsafe {
        core::arch::asm!(
            "ecall",
            in("a7") crate::syscall::SYS_WRITE,
            in("a0") fd,
            in("a1") buf.as_ptr(),
            in("a2") buf.len(),
            lateout("a0") ret,
        );
    }
    ret
}
```

## ELF Binary Rules

- User programs are compiled as statically linked ELF executables.
- The entry point must be `_start` (a naked `global_asm!` stub that sets up the stack and calls `main`).
- Do not rely on `.init_array` / `.fini_array` unless you implement the initialization loop yourself.

## Error Handling

- Syscall wrappers return `isize`; callers must check for negative values.
- Define a shared `Error` enum in `user/src/lib.rs` that maps kernel error codes to named variants.

## no_std in User Space (early phases)

- Until a proper C runtime or user-space `std` is built (Phase 9), user programs are also `#![no_std]`.
- Use the same `core::*` primitives as the kernel.

## Safety Comment in Syscall Wrappers

Every `unsafe` block in syscall wrappers must have a `// SAFETY:` comment explaining why the register values satisfy the kernel's ABI contract.
