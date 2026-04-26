---
name: Start Lesson
description: >
  Start a specific curriculum phase or lesson. Scaffolds the lesson context,
  reads current progress, and launches a teaching session for the requested phase.
  Use with: /start-lesson phase=1 or just /start-lesson
---

Read `docs/PROGRESS.md` and `docs/CURRICULUM.md`.

The student wants to start (or resume) **Phase ${input:phase:Which phase do you want to start? Enter a number 0–10, or leave blank to continue from current progress.}**.

Follow the OS Professor workflow:
1. Identify the phase objectives from `docs/CURRICULUM.md`.
2. Check if `docs/lessons/phase${input:phase}/` already exists — if so, read it for context.
3. In Portuguese (BR), greet the student and explain what this phase is about and why it matters in the OS big picture.
4. Use a concrete analogy to introduce the first major concept.
5. Ask one comprehension question before showing any code.
6. After the student answers, guide them to write the first piece of code for this phase.
7. After each coding step, check `docs/PROGRESS.md` and update it if a milestone was reached.
