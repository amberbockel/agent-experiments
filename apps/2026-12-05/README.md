# Pick Me

**Built:** 2026-12-05
**Category:** business
**One-liner:** Rewrite a service listing so an AI agent shopping on its own books you over three rivals.

## What it does
Three jobs (courier, contract translation, photo resizing). Each gives the agent a task and a budget. You edit your listing's description, price, time, required inputs and sample JSON reply. The agent scores your listing and three rivals live, re-ranks them, and books and pays whoever is first.

## Why it matters
Agent marketplaces now let software find and pay for services with no human reading the page. Listings written for charm lose to listings written for parsing.

## How it works
One scoring function runs on every listing, yours and the rivals': task match (30), price vs budget (25), time vs need (20), inputs asked (15), valid JSON reply (10), minus 4 per sales word (max 12). A "Fix next" list names exactly what the agent could not read. Rows re-rank with transform animation and counters tick up.

## Technical notes
Single offline HTML file, vanilla JS, no network. Honors prefers-reduced-motion. Native inputs and dialog for keyboard access.

## Design notes
Direction: **swiss-minimal**, white, black type, one signal green, thick rules, huge tight Helvetica numerals. It differs from Skill Lint (the last swiss-minimal build) in palette, grid and a ranking-led layout, and from the recent dark, gradient and editorial builds.

## Trend source
Bluerails Discovery, "the rails AI agents use to find and pay you" (Product Hunt, seen Dec 2026).
