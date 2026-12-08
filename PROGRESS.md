# Progress

What has actually happened. **Current state** and **Suggested next step** are a
live snapshot and are rewritten in place. The **Log** is append-only: never
delete or rewrite an entry.

## Current state

December 2026, no code. The window-ventilation concept is dropped and the
project restarts at Phase 0: 2–3 weeks of discovering real problems at the
school, then adapting a proven solution instead of inventing physics. Planned as
a two-person team. Nothing is built yet.

## Suggested next step

- Book the first interviews: caretaker/Schulwart, cleaning staff, cafeteria,
  sports teacher. Fill the discovery log in `PLAN.md` from the first answer.
- Ask the city whether two-person youth entries are accepted.
- For any measurable problem found, start the baseline reading that same week.

## Log

### 2026-12-08 — Dropped the window coach, switched to problem discovery

- **Changed:** rewrote `PLAN.md` around a Phase 0 discovery phase; kept a
  one-line tombstone for the dropped concept; rewrote the snapshot here
- **Why:** a long conversation with a parent produced three objections — the
  ventilation formulas need genuine HVAC expertise to be trustworthy, existing
  apps already do the maths, and the problem was assumed rather than researched.
  New approach: find a real local problem, then adapt a solution whose impact is
  already proven
- **Verified:** files rewritten and re-read; no code exists, so nothing else
  could break
- **Possible next steps:** 15–20 interviews starting with operational staff;
  confirm two-person team rules with `iris@mag.linz.at`; start baselines early

### 2026-12-08 — Set up agent workflow

- **Changed:** created `AGENTS.md`, `PLAN.md`, `PROGRESS.md`
- **Why:** give every session one place to read plans and one durable record of
  completed work, including possible next steps
- **Verified:** all three files exist at the project root and are named so
  OpenCode loads `AGENTS.md` automatically
- **Possible next steps:** add the first real idea to `PLAN.md`; record
  build/run commands in `AGENTS.md` once code exists
