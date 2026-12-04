# Lanes

**Built:** 2026-12-04
**Category:** productivity
**One-liner:** Split a job across parallel coding agents so none edit the same file, then copy one brief per agent.

## What it does
You list tasks and the files each touches, pick 2–4 agents, and assign tasks to lanes. Lanes shows every collision (two agents touching the same file or folder), can put colliding tasks into one lane, or split everything automatically. Each lane produces a ready-to-paste brief: its tasks, the only files it may edit, and the files owned by other agents.

## Why it matters
Running several coding agents at once is now normal, and the common failure is merge conflicts from overlapping edits. Planning file ownership up front is a decision and a communication step that is usually done by guesswork.

## How it works
- Overlap check: exact file match, or a folder path ending in `/` that prefixes another path.
- "Split for me" groups tasks that share files (union-find), then assigns groups to the lightest lane by points. If one group is large, one lane stays heavier and that shows in the load bar.
- Briefs are generated as plain text; state saves to localStorage. Single file, offline, no network.

## Design notes
Direction: **minimal-dark**. It had not appeared in the last 6 builds (recent: soft-gradient-depth, organic-nature, modern-editorial, clean-dashboard-dataviz, monochrome-type-led, swiss-minimal). Cool graphite, one lane color per agent (mint, amber, sky, pink) carrying the meaning, large tight headline, springy presses, animated counters, reduced motion honored.

## Trend source
Product Hunt launches of parallel-agent coding tools (e.g. Kilo Code v7 with parallel agents and a diff reviewer) and team agents in ChatGPT, seen in tonight's scan: https://www.producthunt.com/
