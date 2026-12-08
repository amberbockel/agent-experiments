# Spin and Solve

**Built:** 2026-12-08
**Category:** games
**One-liner:** A pass-and-play word wheel for two to four players: spin, call a letter, solve the phrase.

## What it does
Players take turns spinning a wheel, calling consonants for cash, buying vowels for 250, or trying to solve the hidden phrase. Bankrupt and Lose Turn are on the wheel. Player names are editable, and a game runs three to five puzzles.

## Why it matters
Short, social word games are having a moment (Alphabuster, Weaver and Subtext on Product Hunt). This one is built for one device on a table, with kid-friendly puzzles (food, animals, science, idioms).

## How it works
Single file, vanilla JS, no network. The wheel is generated SVG rotated with a CSS transition. Game state is a plain object: players, used letters, current spin value. Scores animate with a count-up; tiles flip in on reveal.

## Technical notes
Offline, system fonts only, keyboard-accessible buttons (44px+), `prefers-reduced-motion` shortens the spin and flips.

## Design notes
Direction: **modern-editorial**. A serif display face against a clean sans, a navy ink board on a cool paper ground, and one loud object, the wheel. It differs from the recent dashboard, monochrome and dark builds by using full-colour playfulness inside an editorial type frame.

Trend source: [Product Hunt word-game launches such as Alphabuster](https://www.producthunt.com/products/alphabuster-multiplayer-update/launches/alphabuster).
