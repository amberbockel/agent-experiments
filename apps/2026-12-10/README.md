# Judge the Judge

**Built:** 2026-12-10
**Category:** delightful
**One-liner:** Grade eight support replies yourself, see where an automated AI judge slips, then fix its rubric until it agrees with the answer key.

## What it does
You read eight customer-support replies against a short refund policy and mark each Pass or Fail (buttons or the P and F keys). The app then shows your accuracy, a simulated judge's accuracy, and how often you agreed. A bias map plots reply length against judge score. Three rubric switches (check claims against the policy, ignore length, ignore warm tone) move the dots live until the judge matches the key. You can copy the finished rubric as text.

## Why it matters
LLM-as-judge evals are only as good as their rubric, and judges tend to favor long, confident, friendly answers. Doing the grading yourself makes that bias concrete and shows how rubric rules change it.

## How it works
Single-file vanilla HTML/CSS/JS, fully offline. The "judge" is a transparent scoring function: a base of 5, plus half-weight terms for reply length and tone, plus an optional policy-check adjustment. Each rubric switch zeroes a bias term or enables the policy check. Verdict passes at score 5 or above. Dots are SVG groups moved by CSS transforms with spring easing; counters animate with requestAnimationFrame; confetti is a small canvas burst. Reduced motion disables animation.

## Trend source
Product Hunt launches this week, notably Evals by Agnost AI (self-maintaining evals for AI agents), plus PandaProbe, which targets agent errors with validation: https://www.producthunt.com/

## Design notes
Direction: **soft-gradient-depth**. A peach-to-mint gradient with blurred coral and teal orbs, frosted glass panels, layered colored shadows, and spring-eased controls. It differs from the last six builds (maximalist, editorial, dashboard, monochrome type, swiss, minimal dark) by being light, layered and tactile. System fonts only; no all-caps labels, no accent-one-word headings.
