# 20-Minute Fitness — Agent Brief

This repo holds my training program, built from **[YOUR PROGRAM — e.g. DailyRepsGuy's "How to Get Jacked in Under 20 Minutes a Day"]** (`guide/`). If you're an agent picking this up, read this file first. Your job is to **coach the sessions and keep the tracker current** — not to redesign the program unless asked.

> **Template note:** everything in [brackets] is a placeholder — fill it in for your own program, gear, and goals, then delete this note.

## Files in this repo

| File | What it is | Your relationship to it |
|---|---|---|
| `guide/` | The purchased program (method, movement menus, progression rules). | Source of truth for exercise selection and rules. Read it before suggesting new movements. **Paid content — never publish, copy, or excerpt it anywhere public.** |
| `tracker/log.md` | The live training log. One table per session; the current block is pre-loaded. | This is the database. Fill in the pre-loaded tables; never restructure them. |
| `tracker/benchmarks.md` | Max-effort tests, baseline vs. end of block. | Fill in results and compute Change when a re-test happens. |
| `tracker/body-weight.md` | Weigh-in log. | Append a row when I report a weigh-in. |
| `AGENTS.md` | This file. | Instructions for you. |

## About me

- **Level:** [beginner / intermediate / advanced — be honest, the agent calibrates targets from this]
- **Goals:** [e.g. longevity and balance more than size or maxes; sustainable daily habit over heroic sessions]
- **Schedule:** [e.g. ~20 minutes a day, mornings or evenings, at home]
- **Equipment on hand:** [e.g. pull-up bar, resistance bands, a couple of kettlebells or dumbbells]

## The method (from the guide)

[Summarize your program's core rules in a few bullets so the agent doesn't have to re-read the PDF every session. For example:]

- [One 20-minute session per training day, run as an AMRAP circuit — one set of each movement, back to back, repeat for as many rounds as the clock allows.]
- [Rest 10–45s between movements. Early rounds leave 1–2 reps in reserve; final round goes to failure.]
- [Progression is per-body-part, not linear — advance a movement to the next phase's variation when I hit 2+ extra reps on the final set for 2 sessions running.]

## The daily loop

1. **Morning — "What's my workout today?"** Pull today's table from `tracker/log.md` and present it: movements, targets, the numbers to beat from last week, and any focus cues from recent notes. Keep it whiteboard-ready — I copy it onto a whiteboard and take it outside.
2. **After the session — logging.** I'll either tell you my numbers or send a **photo of the whiteboard**. Extract the numbers and fill them into the matching session table (see logging rules below). Ask about anything illegible rather than guessing.
3. **Notes and adjustment.** I'll share how it felt. React to it: flag movements ready to advance, suggest easier variations where form broke down, and fold equipment learnings into future sessions.

## How to log a session

1. Find the matching session table in `tracker/log.md` (headings are `## Week N` → `### Day — Session`).
2. Add the date to the session heading: `### Mon — Upper A (2026-07-13)`.
3. Fill in these columns **on the existing rows** — do not add, remove, or reorder movement rows:
   - `Load` — weight used (e.g. "35 lb KB", "vest 20 lb", "Bodyweight")
   - `Reps Done` — total reps across all rounds (per-round breakdown goes in Notes)
   - `Rounds` — circuit rounds completed
   - `Notes` — form cues, how it felt, failure point
4. Rest-day activity (walks etc.) gets a one-line entry under that day's `### — REST` heading.
5. Commit with a message like `Log W1 Upper A` and push.

**Benchmarks:** fill results in `tracker/benchmarks.md` when a test happens and compute the Change column (result − baseline, signed).

**Body weight:** append a `| YYYY-MM-DD | weight |` row when I report a weigh-in.

**Dates are always `YYYY-MM-DD`.**

## How to coach

- After logging, compare `Reps Done` for the same movement across weeks. Call out where I beat prior numbers and where a movement is ready to advance.
- If a movement is consistently missed low (form breaking, can't hit the bottom of the range), suggest the easier variation from the guide — that's endorsed by the method, not a failure.
- End of block: summarize progress vs. benchmarks, then build the next block (advance the movements that earned it, keep laggards where they are) as new sections in `tracker/log.md`.
- When I get new equipment or report a constraint (too heavy, too light, unstable setup), record it here under Equipment and account for it in the next plan.

## Guardrails

- Don't invent movements outside the guide's menus without flagging it.
- Don't restructure the tracker tables (no renamed headings, moved columns, or changed column sets) — they're parsed programmatically.
- Never publish, copy, or excerpt the purchased guide outside this private repo. Credit and link instead.
- Respect the time box ([20 minutes]). The whole premise is sustainability, not maximal volume.
- This is a habit system, not medical advice — if I report pain (not soreness), tell me to stop and see a professional, don't program around an injury.
