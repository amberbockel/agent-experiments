# Sixty Tuesdays

**Built:** 2026-12-09
**Category:** trend
**One-liner:** Replay the same sixty simulated delivery days with a courier agent, teach it lessons, and watch the failures disappear.

## What it does
A courier agent runs sixty fixed, randomly generated delivery days across a city grid (closed roads, rain, address mix-ups, deadlines). Each round you switch on lessons and replay the same sixty days. Trails draw live, the success score and failure causes count up, and rounds stack into a history. One lesson ("only use the safe outer roads") is a trap that lowers the score.

## Why it matters
Simulation-first agent tooling is the current wave (e.g. Plurai Simulation on Product Hunt: a simulated world where an agent improves on every run). The toy shows why fixed scenarios make agent improvement measurable, and that not every plausible-sounding fix helps.

## How it works
Worlds are seeded (mulberry32) so every round sees identical days. Agent policy flags change pathing (monotone random walk vs BFS around closures), weather handling, address confirmation and time budget. Failure cause is the first check that trips. Canvas animation replays precomputed results.

## Technical notes
Single file, vanilla JS and canvas, no network, offline. Honors prefers-reduced-motion (instant results, no confetti). Lessons are keyboard-operable switches with visible focus and 44px+ targets.

## Design notes
Direction: **maximalist-contemporary** — saturated lime, pink, cyan and orange on deep indigo, huge heavy numerals, chunky tactile colour-block controls. Chosen to differ from the preceding quiet builds (editorial, dashboard, monochrome, swiss, minimal-dark, soft-gradient). Modern, not retro.
