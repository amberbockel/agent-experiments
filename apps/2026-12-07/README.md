# Compaction

**Built:** 2026-12-07
**Category:** trend
**One-liner:** An agent's context window is full: choose what to keep, shrink, or drop, then see what it can still answer.

## What it does
Two sessions (a login bug fix, a team offsite plan) each hold nine items in an agent's context. The window is smaller than the pile. For each item you pick Keep, Summarize (a quarter of the size, gist only) or Drop. Once it fits, the agent is quizzed on six things. Right answers need the right fidelity: some questions need the exact string, others only the gist.

## Why it matters
Context compaction is how long-running agents survive, and it quietly loses the exact details (a line number, a folder name, a dollar cap). The toy makes that tradeoff felt rather than explained.

## How it works
Pure state machine in vanilla JS. Each question names the item it depends on and whether it needs `detail` or `gist`. Keep satisfies both, Summarize only gist, Drop neither. A live stacked bar shows tokens used against the cap.

## Technical notes
Single file, no network, no dependencies. Radio groups for keyboard and screen reader use, 44px+ targets, `prefers-reduced-motion` respected, 375px-first.

## Design notes
Direction: **clean-dashboard-dataviz**. A cool white and navy palette with a blue / amber / grey status scale, sticky meter, tabular numerals. Differs from the last six builds (monochrome type, swiss, minimal-dark, soft-gradient, organic, editorial) by being an instrument panel with data encoding rather than a mood.

## Trend source
Product Hunt's current agent-tooling launches, e.g. Tracea (tracing and team memory for AI agents), plus the broader context-engineering conversation.
