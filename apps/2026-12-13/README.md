# Quiet Quote

**Built:** 2026-12-13 · **Category:** business · **Visual direction:** monochrome-type-led

**One-liner:** Customer went quiet after your estimate? Find out why, and get the one text most likely to win the job back.

## The problem

**Who has it:** the owner or estimator at a small HVAC, plumbing, roofing or remodeling shop. They send 5 to 20 estimates a week from a truck or a phone, and follow-up lives in their head.

**What it costs:** the estimate is the most expensive thing they produce (hours of site visit and pricing), and the job is lost in the silence afterward. Trade-industry sources describe the same pattern: the follow-up never happens, or happens too late, or is a generic "just checking in" that gives the customer nothing to answer.

**Evidence (found in tonight's web search; the build sandbox could not open the pages themselves, so these are search-result summaries, not full reads):**
- Podium, citing Google research: about 70% of customers take over a day to decide which plumbing or HVAC company to hire, so a follow-up that never goes out can lose the job. (homeservices.podium.com, "HVAC sales tips")
- Good Inc., "Ghosted After an Estimate? Here's Why" (April 2026): sticker shock makes customers feel pressured and hit pause. (goodinco.com/resources/news/the-source/2026/04/16/ghosted-after-an-estimate-here-s-why)
- Jobber Community thread, "How do HVAC companies improve their quote conversion rate and follow up with leads": practitioners asking the same question. (community.getjobber.com/discussions/service-based-skilled-trades/…/10839)
- Vendor claims (treat as marketing, not research): a follow-up within 24 hours lifts closing rate 25 to 40%.

## What it does

Pick the job, price, days of silence and what you know about the customer (opened the quote, mentioned price, mentioned another quote, needs a partner's okay, can't wait). The app gives:
1. A rough chance the job is still alive, counted up on screen.
2. A ranked diagnosis of why they went quiet.
3. A text written to remove that specific blocker (price gets a payment option, "comparing" gets a line-by-line checklist, "partner" gets a one-page summary or 10-minute visit, and so on), editable, in warm or short tone.
4. A board that tells you who to text today, biggest dollars first, spaces follow-ups 1/3/5/7 days apart, and writes a polite closing text after three unanswered ones.

## Why it matters

The non-obvious move: don't schedule "follow-ups," diagnose the blocker and answer it. Sequencing tools (Jobber, Housecall Pro, ServiceTitan) send reminders; this merges the diagnosis and the message into one step on a phone, with no account.

## How it works

Single HTML file, no network, no dependencies. Odds: exponential decay on days since sent (`0.5·e^(-d/10)+0.05`), adjusted for signals and multiplied by 0.8 per unanswered text, clamped 3 to 85%. Diagnosis: each blocker accumulates weighted points from your signals plus price position within a rough typical range per job type; the share is normalized. The board is stored in `localStorage` only; the sender name, company and financing APR are editable.

## What it would take to make this a real product

- Replace the rule of thumb with real outcome data: log won/lost with the reason and fit the odds per shop.
- Integrate with Jobber, Housecall Pro or ServiceTitan to import estimates and view/open events (which removes the "did they see it" guess).
- Real SMS sending with two-way replies and quiet hours; consent handling (TCPA).
- Real financing terms and pricing ranges by region instead of editable APR and hard-coded national ranges.
- A small on-device model to tailor the text to what the customer actually wrote.

## Design notes

**monochrome-type-led.** Pure black on near-white, no accent color; hierarchy comes only from a large Iowan/Palatino serif (probability as a hero numeral, the diagnosis as a sentence) against a plain sans for controls. The single memorable moment is the oversized percentage and the message bubble with its hard offset shadow. It differs from the last six builds (minimal-dark, swiss-minimal, organic-nature, soft-gradient-depth, maximalist-contemporary, modern-editorial) by having no color point of view at all. Motion is limited to counters, the bar fill and one reveal; `prefers-reduced-motion` is honored.
