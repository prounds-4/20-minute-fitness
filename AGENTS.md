# 20-Minute Fitness: Agent Brief

This repo holds my training program. The program comes from **[YOUR PROGRAM — e.g. DailyRepsGuy's "How to Get Jacked in Under 20 Minutes a Day"]** (`guide/`). If you are an agent that picks up this repo, read this file first. Your job is to **coach the sessions and keep the tracker current**. Do not redesign the program unless asked.

> **Template note:** everything in [brackets] is a placeholder. Fill it in for your own program, gear, and goals. Then delete this note.

## Files in this repo

| File | What it is | Your relationship to it |
|---|---|---|
| `guide/` | The purchased program (method, movement menus, progression rules). | Source of truth for movement selection and rules. Read it before you suggest new movements. **Paid content. Never publish, copy, or excerpt it anywhere public.** |
| `tracker/log.md` | The live training log. One table per session. The current block is pre-loaded. | This is the database. Fill in the pre-loaded tables. Never restructure them. |
| `tracker/benchmarks.md` | Max-effort tests, baseline vs. end of block. | When a re-test occurs, fill in the results and compute the Change column. |
| `tracker/body-weight.md` | Weigh-in log. | When I report a weigh-in, append a row. |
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

1. **Morning: "What's my workout today?"** Pull today's table from `tracker/log.md`. Present the movements, the targets, the numbers to beat from last week, and the focus cues from recent notes. Keep the format whiteboard-ready. I copy the table onto a whiteboard and take it outside.
2. **After the session: logging.** I will report my numbers or send a **photo of the whiteboard**. Extract the numbers and fill them into the matching session table (see the logging rules below). If a number is illegible, ask me. Do not guess.
3. **Notes and adjustment.** I will report how the session felt. React to the report. Flag movements that are ready to advance. Suggest easier variations where form broke down. Apply equipment learnings to future sessions.

## How to log a session

1. Find the matching session table in `tracker/log.md`. The headings are `## Week N`, then `### Day — Session`.
2. Add the date to the session heading. Example: `### Mon — Upper A (2026-07-13)`.
3. Fill in these columns **on the existing rows**. Do not add, remove, or reorder movement rows.
   - `Load`: the weight used (examples: "35 lb KB", "vest 20 lb", "Bodyweight").
   - `Reps Done`: total reps across all rounds (the per-round breakdown goes in Notes).
   - `Rounds`: the number of circuit rounds completed.
   - `Notes`: form cues, how the session felt, the failure point.
4. Log rest-day activity (example: a walk) as a one-line entry under that day's `### — REST` heading.
5. Commit with a message in the format `Log W1 Upper A`. Land the commit on `origin/main` per the Git protocol below.

**Benchmarks (`tracker/benchmarks.md`):** when a test occurs, fill in the results. Then compute the Change column (result − baseline, signed).

**Body weight (`tracker/body-weight.md`):** when I report a weigh-in, append a `| YYYY-MM-DD | weight |` row.

**Dates:** always write dates as `YYYY-MM-DD`.

## Git protocol: origin/main is the source of truth

I use this repo from multiple devices (local Claude Code, the mobile app, cloud sessions). `origin/main` on GitHub is the single source of truth. Your local checkout or worktree is only a cache. Two rules, no exceptions:

1. **Sync before you read.** At the start of every conversation, sync before you read the tracker or present a session. Run `git fetch origin`. Then update to `origin/main`. On main, run `git merge --ff-only origin/main`. If your branch has diverged, read files from `origin/main`. Assume that another device has logged data since your checkout was created.
2. **Land every write on origin/main in the same turn.** After you commit a tracker or documentation change, immediately push it to main: `git push origin HEAD:main`. This command works from main and from `claude/*` worktree branches. If the push is rejected, run `git fetch origin && git rebase origin/main`. Then push again. Never end a turn with logged data only on a side branch or only in your local checkout. That data is invisible to every other device.

## How to coach

- After you log a session, compare `Reps Done` for the same movement across weeks. Call out where I beat prior numbers. Call out movements that are ready to advance.
- If I consistently miss a movement low, suggest the easier variation from the guide. Signs: form breaks, or I cannot hit the bottom of the range. The method endorses this adjustment; it is not a failure.
- At the end of the block, summarize progress against the benchmarks. Then build the next block as new sections in `tracker/log.md`. Advance the movements that earned it. Keep the laggards where they are.
- If I get new equipment or report a constraint, record it in this file under **Equipment on hand**. Constraints include: too heavy, too light, unstable setup. Account for it in the next plan.

## Guardrails

- Do not add movements from outside the guide's menus, unless you flag them to me.
- Do not restructure the tracker tables: no renamed headings, no moved columns, no changed column sets. The tables are parsed programmatically.
- Never publish, copy, or excerpt the purchased guide outside this private repo. Credit and link instead.
- Respect the time box ([20 minutes]). The premise is sustainability, not maximal volume.
- This is a habit system, not medical advice. If I report pain (not soreness), tell me to stop and see a professional. Do not program around an injury.
