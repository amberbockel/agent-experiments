# Flight Recorder

**Built:** 2026-12-03 · **Category:** games

**One-liner:** Watch an AI agent work in real time and hit stop on the exact step where it goes wrong.

## What it does
Eight short agent jobs play out step by step: thoughts, tool calls, tool results, final message. Exactly one step in each is a slip (a transposed order number, obeying a prompt injection, inventing a result after a tool error, deleting too much). Press Stop (button or Space) on the slip: faster is worth more, streaks multiply, false alarms and misses cost a life. Each round ends with a plain-language explanation of the slip. Three speeds (Calm, Steady, Rapid); best score saved locally.

## Why it matters
As agents act on our behalf, the useful human skill is reading a trace and noticing the moment it went off the rails. The game trains that eye with twelve realistic failure patterns.

## How it works
Single self-contained HTML file, vanilla JS, no network. Twelve hand-written scenarios, eight shuffled per game. Scoring: 100–200 base by reaction time within the slip step's display window, 50 if one step late, times a streak multiplier up to x3. Honors prefers-reduced-motion.

## Trend source
Product Hunt's current agent-observability launches (Tracea "Datadog for AI agents", Kōan "see your AI agents think") — the traces are the product; this makes reading one a reflex game.

## Design notes
Direction: **soft-gradient-depth**. Warm peach-to-mint mist, white cards with layered soft shadows, one coral action. Differs from the last six builds (organic, editorial, dashboard, monochrome, swiss, dark). The tactile Stop key is the one bold element. Timing/reflex archetype, unlike recent draw, mark-up, and explainer builds.
