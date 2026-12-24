# Memory Sweep

**Built:** 2026-12-24 · **Category:** trend

**One-liner:** Paste an agent memory file (CLAUDE.md, AGENTS.md, notes) and decide what to do with every stale, duplicated, contradictory, vague or secret-looking note.

## What it does
Detects five kinds of rot in a memory file, shows each with the exact lines, and offers a suggested fix plus alternatives. A live "cleaned file" preview shows removals and rewrites as you decide; counters show issues, lines removed and estimated tokens saved. Copy or download the result.

## Why it matters
Long-term memory for agents is a current Product Hunt theme (e.g. Harness Memory, "long-term memory for agents across different harnesses", seen on the Product Hunt homepage). Memory only grows, and agents re-read all of it each session: stale notes mislead, contradictions make behavior flip, and keys pasted into notes leak.

## How it works
Pure client-side heuristics, no network: relative-time phrases, token-overlap (Jaccard ≥ 0.7) duplicates, mutually-exclusive term groups (tabs/spaces, npm/pnpm/yarn/bun, test runners, merge strategies, "prefer A over B" handling, always-vs-never), key-shaped secret regexes, and a vague-advice list. Notes scoped with "only" are exempt from contradiction checks. Headings left empty after cleanup are dropped.

## Technical notes
Single file, inline CSS/JS, offline. Output rendered via textContent. Heuristics are deliberately simple and conservative; nothing is applied until you choose.

## Design notes
Direction: **soft-gradient-depth**: mint-to-peach atmospheric gradient, frosted translucent cards, teal-tinted shadows, coral reserved for removals. Differs from the last six builds (monochrome, dashboard, editorial, high-contrast, dark, swiss). Spring-eased presses, counters that tick, a drawn check on completion; reduced motion respected.
