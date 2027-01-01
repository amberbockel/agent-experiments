# Gate Keeper

**Built:** 2027-01-01
**Category:** productivity
**One-liner:** Sort what your AI agent may do alone, must ask about, or never do, and copy a ready permissions block.

## What it does
Pick a starting set of agent actions (coding, inbox and support, books and payments, or empty) or add your own. Each action is rated on three things: can it be undone, who sees it, what does it cost. The ratings suggest a lane: Alone, Ask first or Never. Tap a lane to overrule the suggestion. A live tally and a permissions block (Markdown) update as you go; copy it or download it as `agent-permissions.md` to paste into an agent's instructions.

## Why it matters
Teams handing real work to agents tend to land on two extremes: approve every step, or approve nothing. A deciding tool makes the middle explicit and gives each call a stated reason. Trend source: YC's agent wave (about 74 of 239 Fall 2026 companies pitch an agent, per [FourWeekMBA's directory analysis](https://fourweekmba.com/ai-nearly-1-in-3-new-yc-startups-pitch-an-ai-agent-up-from-17/)) and Howie Liu's Hyperagent, an agent OS for small businesses, discussed in a December 2026 YC interview.

## How it works
Rules, all in the page: anything hard to undo, visible to outsiders or costly goes to Ask first; hard to undo plus outsiders plus money (two of the three at the extreme, with the third at least mild) goes to Never; several mild risks that add up also ask. Overrides are kept per action. State persists in localStorage. The generated text lists the reason next to every Ask first and Never item.

## Technical notes
Single HTML file, vanilla JS, no network, no fonts loaded. Lane and rating controls are native radio groups (keyboard and screen-reader friendly, 44px targets). Counters tick with requestAnimationFrame; reduced motion disables animation.

## Design notes
Direction: **swiss-minimal**. Warm grey paper, ink black, a three-color code (green, cobalt, black) used only for the lanes, a heavy tight grotesque headline and a strict left-aligned grid. It differs from the last six builds (soft-gradient, monochrome type, dashboard, editorial, organic, dark) by being a document-like form with one signal system rather than a themed scene.
