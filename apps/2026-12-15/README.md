# Deposit Letter

**Built:** 2026-12-15 · **Category:** business · **Design:** clean-dashboard-dataviz

## The problem
**Statement:** A tenant moves out and a small landlord has a short, state-set deadline to return the deposit or send an itemized list of deductions, without charging for ordinary wear.

**Who has it:** Owners of one to a handful of rentals who handle move-outs themselves, without a property manager.

**What it costs:** Missing the deadline or failing to itemize can forfeit the right to keep any of the deposit, and some states add double or triple damages. Charging for normal wear (faded paint, small nail holes) is a common reason deductions get reversed.

**Evidence** (legal guides read in tonight's search; no first-hand landlord forum thread surfaced):
- California Courts Self-Help, 21-day rule and receipts over $125: https://selfhelp.courts.ca.gov/guide-security-deposits
- Zillow Rentals Network, returning a security deposit: https://www.zillow.com/rentals-network/security-deposit-refunds
- Rocket Lawyer, security deposit laws by state: https://www.rocketlawyer.com/real-estate/landlords/property-management/legal-guide/security-deposit-laws-by-state

Trend tie-in: YC-backed AI property-management launches (e.g. ProhostAI, Wayline, Haven) target large operators; this is the one-owner version of the same chore: https://www.ycombinator.com/launches/QVu-prohostai-ai-employees-for-property-management-and-hospitality

## What it does
Pick the state and move-out date to see the mail-by date and penalty. Add charges; replacement items are prorated by age and expected life so tenants only pay for life used. Descriptions that sound like normal wear get a warning. A live bar shows where the deposit goes, a checklist flags missing receipts and forwarding address, and a plain-language itemized letter is ready to copy or print.

## Why it matters
It removes the legal-form step: the landlord never drafts the letter or computes depreciation by hand.

## How it works
- Deadline = move-out + statute days (Arizona counts business days). 13 states plus an "Other" default.
- Charge = cost x (1 - min(age, life) / life) for replacements.
- Keyword rules flag likely wear and tear; receipts flagged at $125+.
- Single HTML file, vanilla JS, `localStorage` only, no network.

## What it would take to make this a real product
Verified, versioned statute data for all states (including city rules, interest on deposits, and notice formats), photo and receipt attachments, move-in/move-out condition comparison, certified-mail tracking, and tenant dispute handling. Not legal advice; the in-app data is a summary and must be verified.

## Design notes
**clean-dashboard-dataviz**: cool slate and teal, a segmented deposit bar as the single memorable element, tabular numerals, a count-up refund figure. Differs from the last six builds (editorial, monochrome, dark, swiss, organic, soft-gradient) by being a light, data-forward ledger layout.
