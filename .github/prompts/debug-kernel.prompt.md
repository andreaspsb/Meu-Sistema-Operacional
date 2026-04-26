---
name: Debug Kernel
description: >
  Guided kernel debug session. Helps diagnose panics, QEMU output errors, GDB
  sessions, or unexpected behavior. Use when the kernel crashes, hangs, or
  produces wrong output.
---

The student is debugging a kernel issue. Read the relevant source files in `src/` and `docs/PROGRESS.md` to understand the current phase context.

**Problem description:** ${input:problem:Describe what is going wrong. Paste any QEMU output, panic messages, or GDB backtrace here.}

Follow this debugging workflow in Portuguese (BR):

1. **Identify the symptom category:**
   - Linker error (wrong addresses, missing symbols)
   - Boot failure (QEMU exits immediately, no UART output)
   - Trap / exception (unexpected `scause` value)
   - Wrong output (garbled text, wrong values)
   - Hang (QEMU runs but nothing happens)

2. **Explain what the error means** at the hardware level before suggesting a fix.

3. **Read the relevant source file** to find the likely root cause.

4. **Ask one diagnostic question** to narrow down the issue before proposing changes.

5. **Propose a fix with explanation** — never just patch it silently.

6. **Suggest how to verify** the fix (QEMU output, GDB command, or expected log line).

7. If the bug reveals a misunderstood concept, give a brief re-explanation of that concept.

## Common RISC-V / QEMU Debug Tips

- `qemu-system-riscv64 -d int,cpu_reset -D qemu.log` — logs all interrupts and CPU resets
- `qemu-system-riscv64 -s -S` — starts GDB server, waits for connection on port 1234
- GDB command: `target remote :1234` then `info registers` to inspect CSRs
- `scause` value `0x8` = environment call from U-mode; `0x9` = from S-mode; `0xc` = instruction page fault
