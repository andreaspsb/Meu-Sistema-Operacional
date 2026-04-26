---
name: Review My Code
description: >
  Pedagogical code review with teaching commentary. Reviews kernel or user-space
  Rust code against project standards and explains any issues found.
---

Read the following files to establish context:
- `docs/PROGRESS.md` (current phase)
- `.github/instructions/kernel.instructions.md` (if reviewing `src/`)
- `.github/instructions/userspace.instructions.md` (if reviewing `user/`)

**File(s) to review:** ${input:files:Which file or files should I review? Provide paths relative to the repo root (e.g. src/arch/boot.rs), or type "current" to review the file you have open.}

Perform a code review in Portuguese (BR) using this structure:

## 1. Safety Review
- Are all `unsafe` blocks preceded by a `// SAFETY:` comment?
- Are pointer dereferences sound?
- Are MMIO accesses using `read_volatile` / `write_volatile`?

## 2. Correctness Review
- Are RISC-V register constraints on `asm!` blocks complete?
- Are all linker symbols properly declared with `extern "C"`?
- Are interrupt handlers saving all caller-saved registers?
- Is the control flow correct for the current OS phase?

## 3. Rust Idioms
- Is `core::` used instead of `std::`?
- Are error paths handled (no silent `.unwrap()` in production paths)?
- Are types and function signatures appropriate for a kernel context?

## 4. Teaching Commentary
For each issue found:
1. Explain WHY it is a problem at the hardware or OS level.
2. Show the corrected version.
3. Ask the student if they understand why the fix is necessary.

## 5. Positive Feedback
Call out what is done well — explain why those patterns are good practice in kernel code.
