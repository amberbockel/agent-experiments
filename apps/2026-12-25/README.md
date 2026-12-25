# Declined Work

**Built:** 2026-12-25 · **Category:** business · **Design:** swiss-minimal

**One-liner:** Log what a customer said "not today" to at the repair counter, and get a signed-ready record plus the follow-up texts that bring them back.

## The problem
**Statement:** A customer declines a repair, and the shop has no clean record of what was declined, why it mattered, or when to follow up.

**Who has it:** Service advisors and owners at independent auto repair shops.

**What it costs:** Roughly half of shops say customers are declining or delaying work. Declined work that is never followed up is revenue left in the bay, and an unrecorded safety item is liability. Approval delays (71% of shops) and unanswered calls (85%) make it worse.

**Evidence (read 2026-12-25):**
- MOTOR shop communication survey, Aug 2026: https://www.motor.com/2026/08/automotive-service-shop-communication-survey/
- Kimoby, "How to Win Back Declined Service": https://www.kimoby.com/blog/declined-service-dealership (suggests a text at 2 weeks and a call at 6)
- CBT News, "Dealing with objections for service repairs": https://www.cbtnews.com/dealing-with-objections-for-service-repairs/

Figures come from search-result summaries; the MOTOR page itself could not be fetched from this environment.

## What it does
1. Enter the visit (shop, customer, vehicle, labor rate).
2. Tap the repairs found. Each carries a plain-language consequence and an urgency (safety / soon / can wait).
3. At the counter, mark each one "Do it today" or "Not today".
4. Get a printable customer record with a signature line, plus three follow-up messages (same day, two-week text, six-week call) with dates.

**Non-obvious part:** it detects labor overlap (timing belt + water pump, belt + tensioner, suspension parts, plugs + valve cover gasket). If one is approved today it says "since we're already in there, add the other and save about $X". If both are declined, it pitches booking them together.

## What it would take to make this a real product
Real estimate line items from the shop management system, a verified overlap-labor database by make/model/year, SMS sending with opt-in, a customer-facing approval link, state-specific declined-work wording, and a re-contact queue across all customers.

## How it works
Single HTML file, vanilla JS, no network. State persists in localStorage. Copy and print only; nothing is sent anywhere.

## Design notes
**swiss-minimal.** Heavy grotesque headline, hard rules, a single color system (red/amber/green) used only as functional urgency coding. The customer record is a flat sheet with a hard offset shadow, like a form. It differs from the last six builds (soft-gradient, monochrome, dashboard, editorial, high-contrast, minimal-dark).
