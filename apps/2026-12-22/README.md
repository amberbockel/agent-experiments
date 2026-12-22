# Line Up

**Built:** 2026-12-22
**Category:** games
**One-liner:** A pass-and-play number line game where everyone places the same fraction, decimal, percent or negative and the closest guess scores most.

## What it does
Two to four players share one screen. Each round shows a number (for example 9/10, 62%, −3.5 or 2 3/5). Players take turns, in secret, placing it on an unlabeled number line. When everyone has placed theirs, the true value appears with each guess and how far off it was. Six rounds, then a final scoreboard. Player names are editable, and nothing is hard-coded.

Four topics: fractions (0 to 1), decimals and percents (0 to 1), negatives (−10 to 10), and mixed numbers (0 to 4).

## Why it matters
Placing numbers on a number line is a core grade 5 to 7 skill (Massachusetts standards on fractions, decimals, rational numbers and the number line). Kids learn it best by committing to a guess and seeing the error, not by being told. The reveal shows the equivalence too (9/10 = 0.9, 62% = 0.62), so each round also teaches a conversion.

## How it works
- Tap or drag on the line, or use the arrow keys (Shift for larger steps). The line is exposed as an ARIA slider.
- Score is 100 minus a penalty proportional to the error, as a share of the line. At 20% off or more you score 0. Within 1.2% is a bullseye.
- Handoff screens hide each guess until the reveal.
- Reveal markers animate to their positions, error bars grow out from the answer, and scores count up.

## Technical notes
Single self-contained `index.html`. Vanilla JS and inline CSS, no network calls, works offline. Honors `prefers-reduced-motion` and `prefers-color-scheme`. Safe-area insets, 44px+ targets, and visible focus rings are in place.

## Design notes
**Visual direction: clean-dashboard-dataviz.** The number line is a chart, so the app is built like one: a quiet tabular-figure interface, categorical player colors, error bars that show the gap between guess and truth, and a bar summary at the end. It differs from the last six builds (modern-editorial, high-contrast-type, minimal-dark, swiss-minimal, organic-nature, soft-gradient-depth) and is the first game of the month in a light, data-first treatment.

## Trend source
The network scan (YC launches, Product Hunt) was blocked in tonight's sandbox, so this build is not tied to a specific launch. It is a kid-friendly family game, one of the rotating idea sources, and the previous five builds were all business, so the category needed to change.
