# Kerning Club

**Built:** 2026-11-29 · **Category:** delightful

**One-liner:** Fix the spacing in giant words by eye, then see how close you got to the math.

## What it does
Five words appear with scrambled letter gaps. Drag a letter sideways (everything after it follows) or use arrow keys (Shift for bigger steps). "Lock it in" reveals outlined ghost letters at the computed optical spacing and counts up a 0–100 score; a final average closes the round.

## Why it matters
Design tools are getting agents (Magic Patterns Agent 2.0 and Claude Code Voice Mode were on Product Hunt's front page in this week's scan), which makes a trained eye for detail the differentiator. This toy trains exactly that eye in two minutes.

## How it works
Each glyph is rendered to an offscreen canvas; per-row left/right ink profiles are sampled across the x-height band. For every letter pair, a binary search finds the spacing where the mean white gap area equals a target, with a minimum clearance clamp so shapes never collide. Score = 100 minus mean em error scaled. Fully offline, single file, no network, no dependencies.

## Technical notes
Vanilla JS, pointer events with capture, keyboard slider roles, font size fitted to viewport, reduced-motion respected.

## Design notes
Direction: **monochrome-type-led**. Pure black, white and one grey; the giant word is the entire interface. Differs from recent builds (swiss-minimal, minimal-dark, soft-gradient-depth, organic-nature, high-contrast-type, modern-editorial) by having no color, no cards and no chrome. The one flourish is the springy settle of letters into the ghost positions and the score count-up.
