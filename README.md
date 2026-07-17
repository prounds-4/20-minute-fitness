# 20-Minute Fitness — Claude is my coach

A template for turning [Claude Code](https://claude.com/claude-code) into your personal fitness coach: it builds your training blocks from a program you own, drafts each day's workout, logs your results (from a photo of a whiteboard, if you want), and adjusts week to week as you progress, get new equipment, or tell it how a session felt.

Everything is plain markdown in a git repo — versioned, diffable, readable on your phone, and it doubles as an [Obsidian](https://obsidian.md) vault.

## Why

I'm a busy father, and every year I seem to have less time for fitness, not more. Like a lot of people, I got taken by the 20-minute workout trend online — and unlike most trends, this one actually fit my life. I found a program I liked, bought it, and then did the thing that made it stick: **I let Claude run it.**

Claude is the coach. It built my training blocks from the program's documentation and adjusts them week to week as I make progress and pick up new equipment. The daily loop looks like this:

1. In the morning I ask Claude for my workout.
2. Claude drafts it up from the tracker — movements, targets, what to beat from last week.
3. I write it on a whiteboard, take it to the backyard, and do it.
4. I take a picture of the whiteboard and have Claude extract and log the numbers.
5. I share notes about how it felt, and Claude adjusts.

The result: I have absolutely no excuse anymore. Even living somewhere with brutally hot summers, I can get it done in the shade in the morning or evening. The friction of daily fitness is effectively zero. And it's a better program for this stage of my life — I don't want to throw big weights around in a gym or work out on someone else's schedule in a group class. My goals now are **longevity and balance**, and a sustainable 20 minutes every day beats a heroic hour I'll skip.

## Credit: the method

My program is **["How to Get Jacked in Under 20 Minutes a Day"](https://dailyrepsguy.gumroad.com/l/DailyRepsGuy-PDF)** by **[DailyRepsGuy (Skye Mack)](https://linktr.ee/skyemack4)** — one 20-minute AMRAP circuit a day, phase-based movement progressions, sustainability over maximal volume. It's excellent and inexpensive, and this whole setup exists because of it: **go buy it.**

His guide is paid content and is **not included in this repo** — that's the point of the design. You buy a program (his, or any program you like), drop the PDF into `guide/` (which is gitignored), and Claude reads it as the source of truth for movements and progression rules. This template is the *system around* a program, not a program.

## What's in the template

| Path | What it is |
|---|---|
| [AGENTS.md](AGENTS.md) | The coaching brief — how Claude runs sessions, logs results, progresses movements, and builds the next block. Edit the marked placeholders for your program, gear, and goals. |
| [tracker/log.md](tracker/log.md) | The training log. One markdown table per session; Claude pre-loads a whole block at a time. |
| [tracker/benchmarks.md](tracker/benchmarks.md) | Max-effort tests — baseline vs. end of block. |
| [tracker/body-weight.md](tracker/body-weight.md) | Weigh-ins. |
| `guide/` | Where your purchased program PDF lives. Gitignored so you never accidentally publish someone's paid work. |

## Getting started

1. **Use this template** (or clone it) into a **private** repo — the log is your personal data.
2. **Buy a program** and drop the PDF in `guide/`.
3. **Edit `AGENTS.md`**: fill in the placeholders for your program, your equipment, and your goals.
4. **Open the folder in Claude Code** and say something like:
   > Read AGENTS.md and the guide, then interview me about my level and equipment, and build my first 4-week block in tracker/log.md.
5. Each morning: *"What's my workout today?"* Each evening: send a photo of the whiteboard (or just tell it your numbers) and let it log and react.

Optional: open the folder as an Obsidian vault for a nice reading/editing UI, and add the obsidian-git plugin for sync.

## Why an agent instead of a fitness app

- **It reads *your* program.** Any PDF you buy becomes the coach's manual — no waiting for an app to support it.
- **It remembers context an app can't hold.** "This bell is too heavy for pressing," "grip gave out before back did," "only got 3 rounds — ran out of time." Notes like that actually change next week's plan.
- **The data is yours.** Markdown tables in your own git repo, forever. No subscription, no export button, no dead app taking your history with it.
- **Zero friction.** A photo of a whiteboard is the whole logging UI.
