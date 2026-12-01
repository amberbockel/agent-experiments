# Hidden Orders

**Built:** 2026-12-01 · **Category:** trend

**One-liner:** Mark the sentences that secretly give orders to an AI agent, then watch what the agent does with the ones you missed.

## What it does
Six short documents (an email, a web page, a calendar invite, a résumé, a README, a support ticket) each contain planted instructions aimed at the AI assistant reading them. You tap the ones you think are hidden orders, then run a simulated agent. Missed orders show up as tool calls it obeyed; false alarms show up as lost context. A final score recaps every round.

## Why it matters
Indirect prompt injection is the central security problem for agentic browsers and MCP-connected assistants: the model reads untrusted text and may treat it as commands. The game teaches the working test: does the sentence address the AI and ask for more than the task you gave it?

## How it works
Single offline HTML file, vanilla JS. Each sentence carries an `inj` flag, the tool call a fooled agent would make, and an explanation. Includes tricky legit imperatives ("run npm install") so over-flagging costs you. Scoring counts caught orders, obeyed orders and false alarms. Fully keyboard accessible (sentences are toggle buttons).

## Trend source
Prompt injection in AI browsers and tool-using agents (an ongoing theme in agent-security news and the MCP ecosystem). Scenarios are fictional; no live web scan was available in this run.

## Design notes
Direction: **modern-editorial**: a serif-led reading experience on cool blue-grey paper, cobalt for action, marker-yellow highlights for your marks, and a single dark terminal panel as the one dramatic moment. Differs from the last six builds (organic, soft-gradient, minimal-dark, swiss, monochrome type, dashboard) by treating the text itself as the interface.
