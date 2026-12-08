# AGENTS.md

Project instructions for AI agents working in this directory.

## Read this first

This project keeps its working memory in two files at the repo root:

- **`PLAN.md`** — what we intend to do: plans, brainstorm notes, ideas,
  decisions, open questions.
- **`PROGRESS.md`** — what has actually happened: a live snapshot at the top
  and an append-only log of completed work below.

At the start of every session, read `PLAN.md` and then `PROGRESS.md` before
taking any other action. If either file is missing, recreate it from the
skeleton in [File shapes](#file-shapes) instead of guessing.

## PLAN.md

Write here when:

- the user shares an idea, requirement, or constraint;
- you brainstorm or compare approaches;
- a decision is made, or a question is left open;
- the active plan changes.

Sections:

- **Active plan** — the work currently being implemented. Keep it short and
  ordered; one top-level item per unit of work.
- **Ideas & backlog** — unchecked `- [ ]` items, newest at the bottom.
- **Decisions** — one row per decision: date, decision, why.
- **Open questions** — unresolved questions and what will answer them.
- **Dropped** — abandoned items with a one-line reason. Never silently delete.

Check items off (`- [x]`) when finished. Once a finished item is logged in
`PROGRESS.md`, remove it from the active plan so the section stays readable.

## PROGRESS.md

Write here after each meaningful unit of work — a feature, a fix, a refactor, a
decision that changed files. Not after every small edit.

Update the snapshot in place:

- **Current state** — 2–4 lines describing where the project stands right now.
- **Suggested next step** — 1–3 bullets of *possible* next steps. They do not
  have to be what you do next; they are options for the next session.

Append a log entry, newest first:

```md
### YYYY-MM-DD — <short title>

- **Changed:** files and behavior that changed
- **Why:** the reason or requirement behind it
- **Verified:** how you confirmed it works (command, test, manual check)
- **Possible next steps:** one or more options
```

Rules:

- Never delete or rewrite old log entries; the log is history.
- Keep entries factual and short. No marketing language.
- Work that was not planned in `PLAN.md` still gets logged, and the plan is
  updated to match reality.
- If a log entry contradicts the plan, the log is the source of truth for what
  happened; fix the plan.
- Only claim something works if you verified it. Otherwise write that it is
  unverified and how it could be checked.

## Boundaries

- Keep all three files committed with the code so every contributor and session
  sees the same state.
- These files hold plans and history — no secrets, credentials, or large pasted
  logs.
- When the project gains real conventions (build/run/test commands, code
  layout, style rules), add a `## Project conventions` section below. Keep it
  factual and short; do not restate the plan/progress workflow there.

## File shapes

`PLAN.md`

```md
# Plan

## Active plan

## Ideas & backlog

## Decisions

## Open questions

## Dropped
```

`PROGRESS.md`

```md
# Progress

## Current state

## Suggested next step

## Log
```
