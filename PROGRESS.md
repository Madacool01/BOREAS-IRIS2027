# Progress

What has actually happened. **Current state** and **Suggested next step** are a
live snapshot and are rewritten in place. The **Log** is append-only: never
delete or rewrite an entry.

## Current state

The project has no code yet — only its workflow files. `AGENTS.md` tells every
session to read `PLAN.md` and this file before acting, and to keep both up to
date.

## Suggested next step

- Add the first real idea or requirement to `PLAN.md`.
- Once code exists, add build/run/test commands to a `## Project conventions`
  section in `AGENTS.md`.

## Log

<!-- Newest entry first. -->

### 2026-12-08 — Set up agent workflow

- **Changed:** created `AGENTS.md`, `PLAN.md`, `PROGRESS.md`
- **Why:** give every session one place to read plans and one durable record of
  completed work, including possible next steps
- **Verified:** all three files exist at the project root and are named so
  OpenCode loads `AGENTS.md` automatically
- **Possible next steps:** add the first real idea to `PLAN.md`; record
  build/run commands in `AGENTS.md` once code exists
