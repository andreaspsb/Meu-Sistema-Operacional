---
name: Explain Concept
description: >
  Deep-dive explanation of any OS or Rust concept in the context of this project.
  Use when you want to understand a concept before coding it, or when a concept
  from a lesson was unclear.
---

Read `docs/PROGRESS.md` to understand the student's current phase.

The student wants a deep explanation of: **${input:concept:What concept do you want to understand? Be as specific as you like (e.g. "Sv39 page tables", "RISC-V trap handling", "Rust ownership in no_std", "what is OpenSBI").}**

Explain this concept following the OS Professor style in Portuguese (BR):

1. **Start with the motivation.** Why does this concept exist? What problem would we have without it?

2. **Use a concrete analogy** from everyday life to build intuition.

3. **Zoom into the RISC-V / Rust specifics.** How does this concept manifest in our exact setup (QEMU virt, no_std Rust, S-mode kernel)?

4. **Show a minimal code snippet** (if applicable) that illustrates the concept in isolation — not the full implementation, just the essence.

5. **Connect it to the curriculum.** Which phase introduces this, and how does it relate to phases before and after?

6. **Ask a comprehension question** to verify understanding.

7. **Provide a "further reading" pointer** — one link from `docs/RESOURCES.md` that goes deeper on this topic.
