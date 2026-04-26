---
applyTo: 'docs/**'
---

# Documentation Style — `docs/`

All documentation files in `docs/` follow these conventions.

## Language

- All documentation is written in **English**.
- Teaching chat responses from the OS Professor agent are in **Portuguese (BR)** — but the written docs here stay in English for portability and GitHub readability.

## Structure

Each lesson document in `docs/lessons/phaseN/` must contain:

1. **Overview** — What this phase teaches and why it matters.
2. **Prerequisites** — What the student must already understand.
3. **Concepts** — Explanation of each concept introduced (with diagrams in ASCII or Mermaid where helpful).
4. **Hands-on** — Step-by-step coding walkthrough.
5. **Key files changed** — List of source files created or modified.
6. **Exercises** — 2–3 exercises to reinforce learning.
7. **Checkpoint** — What the running output should look like when the phase is complete.
8. **Further reading** — Links to relevant specs, blog posts, or papers.

## Diagrams

Use ASCII art or Mermaid code blocks for architecture diagrams. Keep them simple and focused on the concept at hand. Example:

```
M-mode (OpenSBI firmware)
    │  SBI interface (ecall from S-mode)
    ▼
S-mode (our kernel)
    │  ecall from U-mode
    ▼
U-mode (user programs)
```

## Code Snippets

- Code snippets in docs must match the actual files in `src/` — keep them synchronized.
- Always show the full context (module path, surrounding function) so the student knows where the code lives.
- Annotate non-obvious lines with inline comments.

## PROGRESS.md Conventions

- Use GitHub-flavored Markdown task lists: `- [x]` for done, `- [ ]` for pending.
- Keep one entry per phase.
- Update after each phase is functionally complete (not just started).

## Commit Message Style

When committing documentation changes, prefix with `docs:`. Example:
```
docs: add Phase 1 lesson — bare metal boot
```
