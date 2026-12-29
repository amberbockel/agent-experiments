# Pawn Race

**Built:** 2026-12-29
**Category:** games
**One-liner:** Chess with only pawns: race one across the board first, pass and play or take on the computer, with a live meter showing who is winning.

## What it does
Each side has eight pawns. Pawns step forward (two on their first move) and capture diagonally. First pawn to reach the far edge wins; a player with no legal move loses. Play pass-and-play (names are editable, never hard-coded) or against a computer at three levels. Tap a pawn to see its moves, ask for a suggested move, undo, or flip the board. Keyboard play works with arrow keys and Enter.

## Why it matters
Pawn races teach counting tempo, blocking and trading, the heart of chess, in about five minutes. It is a family-friendly game with no setup and suits grade 5–7 strategy practice.

## How it works
- Single file, vanilla JS, no network. Board is a 64-cell array; rules in `moves()` and `result()`.
- The computer uses negamax with alpha-beta pruning (depth 1/3/5, Easy also blunders sometimes). A passed-pawn evaluation scores races.
- The "Who is ahead" meter is a depth-4 search from the current position, mapped through tanh. Hints use the same search.
- Simplifications: no en passant; if you cannot move, you lose (no draws).

## Design notes
Direction: **clean-dashboard-dataviz**. The board is paired with a small analytics panel: advantage meter, steps-to-win counters and a per-pawn progress bar chart, so the strategy becomes readable data. Cool grey-blue neutrals with a blue vs. amber pair for the sides. It differs from the last six builds (editorial, organic, dark, swiss, gradient, monochrome) by being a light, data-forward interface. Motion is limited to pieces sliding, springy selection, the meter easing and a counted-up result.

## Trend source
Inspired by "Take Take Take", a chess product in the Product Hunt top ten for Dec 21–27, 2026 (https://huntmonitor.co/week/2026-w52/).
