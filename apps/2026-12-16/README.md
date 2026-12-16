# Close Out Tips

**Built:** 2026-12-16 · **Category:** business · **Design:** soft-gradient-depth

## The problem
**Statement:** At close, a small restaurant owner or shift manager has to split a pool of cash and card tips by hand, fairly, legally, and in bills they actually have in the drawer.

**Who has it:** Owners and shift managers of small restaurants, cafés and bars that pool tips.

**What it costs:** Time every night, uneven or disputed payouts, and legal exposure. Managers and owners can't share in a pool, and workers paid a lower cash wage must still reach full minimum wage after tips, so the employer owes any gap.

**Evidence** (sources read in tonight's search; no first-hand owner forum thread surfaced, and the vendor sites could not be fetched directly, so these come from search-result summaries):
- Homebase, tip pooling guide (hours- or points-based formulas, managers excluded, minimum-wage make-up): https://joinhomebase.com/blog/a-guide-to-taking-the-headache-out-of-tip-splitting/
- Paychex, tip pool = pool ÷ total hours: https://paychex.com/articles/payroll-taxes/reporting-tip-income-with-tip-pool
- Xero small business spreadsheet survey, 77% of owners run operations in spreadsheets, about 11.9 hours a week (vendor survey, directional): https://smallbiztrends.com/small-business-owners-burdened-by-spreadsheet-work-missing-growth-opportunities/

Trend tie-in: YC's Spring 2026 Requests for Startups pushes full-stack AI for a vertical, and 2026-batch companies like Kebra automate restaurant-and-trades back office: https://ycombinator.com/rfs

## What it does
Enter cash and card tips, pick hours-based or points-based splitting, list who worked. It returns each person's exact share (largest-remainder rounding, so shares always total the pool to the cent), a whole-dollar cash envelope with the bills to hand over, the amount that goes on payroll, and a minimum-wage top-up if a tip credit applies. It also totals the bills to pull from the drawer, copies a text summary, and prints envelope slips.

## Why it matters
The step it removes: figuring out who gets which bills. Cash is split in whole dollars and the remainder rolls into payroll, so no one makes change at close.

## How it works
- Pool = cash + card, minus an optional card fee on card tips only.
- Weight = hours (or hours × role points). Managers are always excluded; kitchen staff are excluded when a tip credit is on.
- Cash envelope = floor(share × cash ÷ pool) in whole dollars; the rest goes to payroll. Bills use greedy $20/$10/$5/$1.
- Tip-credit check: cash wage + tips per hour vs. full minimum wage.
- Single file, no network, state saved in localStorage.

## What it would take to make this a real product
State-by-state rules (fee deductions, tip credit limits, daily overtime), POS tip import (Toast, Square), payroll export, shift history with an audit trail, and per-location role weights.

## Design notes
Direction: **soft-gradient-depth**. A blurred peach, sun and lilac gradient field, frosted translucent cards with plum-tinted shadows, and one memorable element: the white payout "envelopes" with a color edge per person and chips for each bill. It differs from the last six builds (dashboard, editorial, monochrome, dark, Swiss, organic) by being warm, soft and rounded. Motion is limited to counters ticking and chips popping, and it honors prefers-reduced-motion. Calculator, not legal advice.
