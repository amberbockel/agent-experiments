# Slow Learner

**Built:** 2026-12-02
**Category:** delightful

**One-liner:** Draw a garden, then watch a snail teach itself the way to the lettuce.

## What it does
An 8x8 garden. You draw rocks and ponds, then press play. A snail starts with no knowledge, wanders, and gradually learns the shortest safe route to the lettuce. A green glow shows how good it thinks each square is, arrows show the direction it would pick, and a sparkline shows walks getting shorter. Edit the garden mid-lesson and it has to unlearn the old route.

## Why it matters
Reinforcement learning is how agents get better by trial and error, but it is usually shown as equations. Here the learning is visible and playful, and the edit-while-learning moment makes the core idea of exploring vs. exploiting tangible.

Trend source: Product Hunt's current launch lists feature agent simulation tools such as Plurai Simulation ("a simulated world that makes your agent improve on every run"). This is a toy-scale version of that loop. https://www.producthunt.com/

## How it works
Tabular Q-learning, fully in the browser: 64 states x 4 actions, alpha 0.5, gamma 0.93, epsilon-greedy with decay (0.975 per walk, floor 0.04). Rewards: lettuce +1, pond -1 and the walk ends, rock bump -0.1, each step -0.02, 150-step cap. Changing the terrain bumps exploration back up so the snail re-explores.

## Technical notes
Single self-contained HTML file, vanilla JS, no network, works offline. Grid cells are real buttons with row/column aria-labels, keyboard paintable. Pointer-drag painting. Respects prefers-reduced-motion. 44px targets, safe-area insets, checked at 375px.

## Design notes
Visual direction: **organic-nature**. Moss-green board, sage gradient ground, lichen-yellow glow for learned value, pond blue, a single bloom-pink shell. Serif display with rounded sans UI. Chosen for a soft, living feel, different from the recent run of editorial, dashboard, type-led, Swiss and dark builds. The one memorable element is the glow spreading backward from the lettuce as the snail learns.
