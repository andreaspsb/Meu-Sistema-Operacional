# Development Environment Setup

Everything you need to build and run the RISC-V kernel on your machine.

---

## Prerequisites Summary

| Tool | Purpose | Version |
|------|---------|---------|
| Rust + Cargo | Kernel compilation | stable (with nightly for some features) |
| `riscv64gc-unknown-none-elf` target | Cross-compilation for RISC-V bare metal | via `rustup` |
| QEMU | RISC-V system emulator | ≥ 7.0 |
| GDB (RISC-V) | Debugging | `gdb-multiarch` or `riscv64-unknown-elf-gdb` |

---

## Step 1 — Install Rust

If you don't have Rust yet:

```powershell
# Windows — download and run rustup installer
Invoke-WebRequest -Uri "https://win.rustup.rs" -OutFile rustup-init.exe
.\rustup-init.exe
```

Or visit https://rustup.rs.

After installation, verify:

```powershell
rustc --version   # should print rustc 1.x.x
cargo --version   # should print cargo 1.x.x
```

---

## Step 2 — Add the RISC-V Target

```powershell
rustup target add riscv64gc-unknown-none-elf
```

Verify it was added:

```powershell
rustup target list --installed
# should include: riscv64gc-unknown-none-elf
```

---

## Step 3 — Install QEMU with RISC-V Support

### Windows

Download the QEMU installer from https://www.qemu.org/download/#windows

Make sure to include **RISC-V system emulators** during installation (should be included by default).

After installation, add QEMU to your PATH, then verify:

```powershell
qemu-system-riscv64 --version
# QEMU emulator version 8.x.x (...)
```

### WSL2 / Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install qemu-system-misc
qemu-system-riscv64 --version
```

### macOS (Homebrew)

```bash
brew install qemu
qemu-system-riscv64 --version
```

---

## Step 4 — Install a RISC-V GDB (for debugging)

### Windows / WSL2

```bash
sudo apt install gdb-multiarch
```

Then use `gdb-multiarch` in place of `riscv64-unknown-elf-gdb`.

### macOS

```bash
brew install riscv-gnu-toolchain
```

---

## Step 5 — Install `cargo-binutils` (optional but useful)

Provides `cargo-objdump`, `cargo-objcopy`, `cargo-nm` — useful for inspecting your kernel binary.

```powershell
cargo install cargo-binutils
rustup component add llvm-tools-preview
```

---

## Step 6 — VS Code Extensions

Install these extensions for the best development experience:

| Extension | ID | Purpose |
|-----------|----|---------|
| **rust-analyzer** | `rust-lang.rust-analyzer` | Rust language server (autocomplete, errors) |
| **GitHub Copilot** | `github.copilot` | AI pair programming |
| **GitHub Copilot Chat** | `github.copilot-chat` | OS Professor agent and prompts |
| **RISC-V Support** | `zhwu95.riscv` | RISC-V assembly syntax highlighting |
| **Even Better TOML** | `tamasfe.even-better-toml` | Cargo.toml editing |

---

## Step 7 — Verify Everything Works

Create a test project to confirm the cross-compilation toolchain works:

```powershell
cargo new --bin test-riscv
cd test-riscv
```

Add to `Cargo.toml`:
```toml
[profile.dev]
panic = "abort"

[profile.release]
panic = "abort"
```

Replace `src/main.rs` with:
```rust
#![no_std]
#![no_main]

use core::panic::PanicInfo;

#[no_mangle]
pub extern "C" fn _start() -> ! {
    loop {}
}

#[panic_handler]
fn panic(_info: &PanicInfo) -> ! {
    loop {}
}
```

Then build:
```powershell
cargo build --target riscv64gc-unknown-none-elf
# Should succeed with no errors
```

---

## Running the Kernel in QEMU

Once Phase 1 is complete, the standard run command is:

```powershell
qemu-system-riscv64 `
  -machine virt `
  -nographic `
  -bios default `
  -kernel target/riscv64gc-unknown-none-elf/debug/kernel
```

### QEMU key shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+A` then `X` | Kill QEMU |
| `Ctrl+A` then `C` | Enter QEMU monitor |

---

## Debugging with GDB

Start QEMU in debug mode (waits for GDB before starting):

```powershell
qemu-system-riscv64 `
  -machine virt `
  -nographic `
  -bios default `
  -kernel target/riscv64gc-unknown-none-elf/debug/kernel `
  -s -S
```

In a second terminal, connect GDB:

```bash
gdb-multiarch target/riscv64gc-unknown-none-elf/debug/kernel
(gdb) target remote :1234
(gdb) break kmain
(gdb) continue
```

---

## `.cargo/config.toml` (project-level)

Create this file in the repo root to set the default build target and linker:

```toml
[build]
target = "riscv64gc-unknown-none-elf"

[target.riscv64gc-unknown-none-elf]
rustflags = [
    "-C", "link-arg=-Tkernel.ld",  # use our linker script
]
runner = "qemu-system-riscv64 -machine virt -nographic -bios default -kernel"
```

With this in place, `cargo build` automatically targets RISC-V, and `cargo run` launches QEMU directly.

---

## Troubleshooting

**`error: linker 'riscv64-unknown-elf-ld' not found`**
→ You don't need the GNU RISC-V toolchain for Rust cross-compilation. Rust uses LLVM's linker (`lld`). Add this to `.cargo/config.toml`:
```toml
[target.riscv64gc-unknown-none-elf]
linker = "rust-lld"
```

**QEMU exits immediately with no output**
→ The kernel binary is probably not at address `0x8020_0000`. Check your linker script. Run with `-d cpu_reset` to see the reset reason.

**`can't find crate for 'std'`**
→ You forgot `#![no_std]` in the crate root.
