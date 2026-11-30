# Blast Radius

- **Built:** 2026-11-30
- **Category:** business
- **One-liner:** Decide how much autonomy to give an AI agent, see how far a bad day could spread, and export the policy.

## What it does
Eight agent capabilities (read inbox, send email, pay, edit records, delete, deploy, post publicly, draft) each get a four-step dial: off, suggest, ask me, auto. A spending limit and four safety nets (audit log, kill switch, rate limit, dry run) shrink the damage. A radar chart and a 0-100 score update live, with a verdict, the single biggest lever to pull, and a copyable policy.

## Why it matters
Teams are handing agents real access faster than they write down the rules. This turns a vague worry into a decision: ship, pilot, or hold, and a policy you can paste into a prompt or runbook.

## How it works
Each capability has a severity and an irreversibility weight. Risk per spoke = severity x irreversibility x autonomy multiplier (off 0, suggest .08, ask .3, auto 1), scaled by the spending limit for money, then multiplied by every enabled safety net. Score = 100 x (1 - e^(-0.7 x sum)). Tiers: Contained, Notable, Wide, Company-wide. The "biggest lever" re-scores with the top spoke stepped down one level.

## Technical notes
Single file, vanilla JS and inline SVG, no network, offline. Score and radar ease toward targets with requestAnimationFrame; prefers-reduced-motion jumps straight to values. Radio groups and checkboxes are native, 44px targets, visible focus.

## Design notes
Direction: **clean-dashboard-dataviz**. Cool grey canvas, white panels, one teal interactive color, and a risk color (green, teal, amber, red) that shifts the whole result panel. Differs from the recent minimal-dark, swiss-minimal and monochrome builds by being a light, instrument-style readout.

## Trend source
YC-backed agent infrastructure launches (AgentMail inboxes for agents, agent failure monitoring, agent insurance) listed in the YC 2026 AI directory and Launch HN; Garry Tan's Nov 2026 remarks on personal agents.
