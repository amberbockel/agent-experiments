# Chime Garden

**Built:** 2026-12-31 · **Category:** delightful

**One-liner:** Plant glowing bells on a grid, let a slow light sweep them into music, and watch the whole garden ring at your local midnight.

## What it does
A 16 x 7 grid of soft pentatonic bells. Tap (or use arrow keys + Enter) to plant a bell; a playhead sweeps left to right and rings each one with ripples and sparks. A live countdown runs to 00:00 on Jan 1 in the visitor's own time zone, and at zero a rising-and-falling finale rings. "Plant a tune" seeds a melody, "Ring in the year now" previews the finale, speed is adjustable.

## Why it matters
It's New Year's Eve: a small, calm, shareable toy that makes a user a composer in one tap, with no wrong notes (everything is D major pentatonic).

## How it works
Single HTML file, vanilla JS, canvas rendering, Web Audio synthesis (three sine partials per bell with inharmonic overtones, exponential decay, low-pass master). No network, no assets, works offline.

## Technical notes
- Audio starts only after a user gesture (browser autoplay rules).
- Countdown uses `new Date(year+1,0,1)` local time and rolls forward after the finale.
- `prefers-reduced-motion` disables pulses, sparks and staggered finale; the app stays fully usable.
- Keyboard: canvas is focusable, arrows move a visible cursor, Enter/Space plants. 48px buttons, safe-area padding, tested at 375px.

## Design notes
Direction: **soft-gradient-depth** (frosted glass panels, colored shadows, luminous orbs on a dusk gradient). It differs from the last six builds (monochrome type, dataviz dashboard, editorial, organic, dark minimal, swiss), which were all utilitarian business tools; this one is a playful generative toy.

## Trend source
Product Hunt's December 2026 leaderboard is dominated by AI-agent work tools (Solid, Viktor Jobs, Lenz): https://producthunt.com/leaderboard/daily/2026/12/9.md . Tonight is intentionally the counterweight, a delightful, human-scale, no-AI toy after a run of business tools. (ycombinator.com was unreachable from this sandbox, so no YC launch was cited.)
