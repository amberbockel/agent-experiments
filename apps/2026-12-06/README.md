# Next Word

**Built:** 2026-12-06 · **Category:** delightful

**One-liner:** Build sentences from a tiny language model's guesses, then teach it your own words and watch the guesses change.

## What it does
A pile of text trains a word-level model in your browser. The model shows what could come next, sized by probability. Tap a guess to extend the sentence, run Autopilot (with a Safe/Wild dial), teach it a sentence of your own, or swap in a new training text.

## Why it matters
Small on-device models are everywhere right now (Qwen3.6-27B and MCP integrations were on Product Hunt this week). This is the smallest honest version of the idea: next-word prediction is just counting, and you can see the counts.

## How it works
A trigram table with bigram fallback, built from tokenized text. Autopilot samples from the distribution with a temperature-style exponent. All on-device, no network, no model download.

## Technical notes
Single HTML file, vanilla JS, offline. Counters tick with rAF and respect prefers-reduced-motion. 44px targets, visible focus, safe-area insets, light and dark.

## Design notes
Direction: **monochrome-type-led**. One weight-heavy grotesque, ink on cool gray, and probability expressed purely as type size. Different from the recent run of swiss-minimal, minimal-dark, soft-gradient-depth, organic-nature and modern-editorial.

Trend source: Product Hunt launches (searched 2026-12-06; the scan returned thin, undated results).
