# Plan

Plans, brainstorm notes, and ideas for this project. Everything here is
*intended* work. What has actually been done is recorded in `PROGRESS.md`.

## Project brief

**Award:** IRIS – Umweltpreis 2027, the Environmental Award of the City of Linz
(Magistrat Linz, Planung/Technik/Umwelt; contact iris@mag.linz.at). Recognises
practical, locally impactful work in climate protection, energy efficiency,
climate adaptation, and nature conservation within Linz.

**Hard dates**

- 2027-04-05 — submission deadline (online city platform; registration and
  consent reviewed with a parent/guardian or teacher)
- 2027-06-15 — award ceremony

**Youth category:** open to youth living or studying in Linz; three main prizes
of €800 plus certificates.

**What actually wins**

- A *real, already implemented* project — not a drawing, poster, or purely
  theoretical paper.
- Judged on concrete documentation: written description, photos, video, and
  measured real-world results.
- The jury is tired of posters and cleanup days; a working system with numbers
  stands out.

**Team:** two people (Mahdiar + one teammate, name TBD), one teacher sponsor.
Team entry still needs confirming with the city.

**Maker**

Mahdiar Akbarzadeh, 14, Linz-Urfahr, Europagymnasium Linz (LISA).
Python / OpenCV / MediaPipe vision work, agent and automation tooling, C++
competitive programming (Codeforces 1024), computational physics and
biomechanics simulation. Goal: AI/ML at MIT.

## Active plan

**Phase 0 — Problem discovery. 2026-12-08 → ~2027-01-05 (hard stop).**

Goal: a ranked shortlist of real problems in the school and its immediate
surroundings, each backed by evidence, not assumption. Then find proven
solutions elsewhere that can be adapted rather than invented.

Method:

1. **Interview widely.** Priority order: caretaker/Schulwart, cleaning staff,
   cafeteria staff, sports and biology teachers, IT, then classmates. The
   caretaker is the highest-yield interview in any school — they know every
   leaking tap, flickering light, draughty room, and thing that keeps breaking.
2. **Log every problem** with: who reported it, how often it happens, who is
   affected, what it costs (time, €, waste, comfort), **what has already been
   tried and why it failed**, and whether it can be **measured directly**.
3. **Start the baseline immediately** for anything measurable — meter readings,
   counts, weights, temperatures. A baseline taken during discovery is free
   data later.
4. **Search for proven solutions**, with sources. Ask whether a known fix
   exists that people here simply have not researched.
5. **Score candidates** on: strength of local evidence, direct measurability,
   feasibility for two students before April, jury appeal, and whether a proven
   solution can be adapted.

**Phase 1 — Solution and build. January → end of February.**
Adapt the chosen proved solution to this school; build the software only where
software is genuinely the fix.

**Phase 2 — Measure, document, submit. March → 2027-04-05.**
Before/after evidence, demo video, written submission in German.

**Evidence rule (replaces modelled formulas):** prefer measurements that need
no model — meter readings, counts, weights, direct before/after under
comparable conditions. If a number can only be produced by a formula, treat it
as an estimate and say so. The award asks for *our* measured result, so a
solution that only has someone else's published numbers is not enough on its
own; the local effect still has to be measured.

**Deliverables:** a real change made at the school, before/after evidence, demo
video, German written submission, reproducible repo (if software is involved).

## Problem discovery log

| Date | Who | Problem | Frequency / size | Affected | Already tried and failed? | Directly measurable? |
| ---- | --- | ------- | ---------------- | -------- | ------------------------- | -------------------- |
| —    | —   | —       | —                | —        | —                         | —                    |

## Ideas & backlog (unverified leads, not conclusions)

- [ ] Chalk vs. markers: cost, dust, air quality, waste.
- [ ] Cooling the school without buying air conditioners (shading, night
      ventilation, passive measures).
- [ ] Sports pitch watering: best time of day for grass growth without making
      the surface slippery for students.
- [ ] Adapt the Linz district-heating idea in reverse — the city already pipes
      heat; is there a local version of that "obvious in hindsight" fix?
- [ ] Confirm whether the youth category accepts two-person teams, and how
      prize money and certificates are credited.

## Decisions

| Date       | Decision                                                                                       | Why                                                                                       |
| ---------- | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 2026-12-08 | Track work in `PLAN.md` + `PROGRESS.md`, driven by `AGENTS.md`                                   | Gives every session a plan to read and a durable record of work                            |
| 2026-12-08 | Enter as a two-person team with one teacher sponsor and a few beta testers                       | Shared load, one clear technical owner, institutional backing                              |
| 2026-12-08 | Drop the Stoßlüften Coach; start with 2–3 weeks of problem discovery                             | The heat-loss formulas need HVAC expertise to be trustworthy; existing apps already compute them; the problem was assumed, not found |
| 2026-12-08 | Prefer proven external solutions to be adapted locally, over inventing new physics               | Inherited evidence is stronger than a model we cannot validate                            |

## Open questions

- Does the IRIS youth category accept two-person teams, and how are money and
  certificates credited? Ask `iris@mag.linz.at` before promising anything.
- Who is the teammate, and what do they own? (Documentation and measurements
  vs. code — deciding this early prevents two people editing one small repo.)
- Which teacher sponsors the project, and do they have a problem in mind?
- Discovery scope: school only, or school plus the immediate neighbourhood?
- How many interviews count as enough? Suggested floor: 15–20 people, including
  at least three operational staff.
- What is the hard cut-off for choosing the problem? Currently ~2027-01-05,
  because the build and measurement window shrinks fast after that.

## Dropped

- **Smart Window-Ventilation (Stoßlüften) Coach** — dropped 2026-12-08.
  Reason: the ventilation and heat-loss formulas depend on details an HVAC
  specialist studies for years, so the resulting "impact" would look precise on
  paper without being true; existing apps already perform these calculations;
  and the problem was assumed rather than discovered. Superseded by Phase 0.
