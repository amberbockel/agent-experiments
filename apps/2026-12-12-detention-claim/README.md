# Detention Claim

**Built:** 2026-12-12 (second build of the day; slug suffixed because `apps/2026-12-12/` already holds Fill the Chair) · **Category:** business
**One-liner:** Paste your rate confirmation and your dock times. Get what detention pay you're owed, the clauses that could void it, and a claim email ready to send.

## The problem
**Statement:** Owner-operator truckers wait hours at shipper docks, then lose the detention pay because the rate confirmation's fine print (clock starts at appointment, broker approval required, short claim window, missing documents) wasn't met.

**Who has it:** Owner-operators and small carriers hauling for freight brokers.

**What it costs:** Unpaid hours at roughly $50 to $100/hour, plus the evening spent assembling a claim that may still be refused.

**Evidence (read via web search on 2026-12-12; excerpts only, the pages themselves were not fetched):**
- FreightWaves on detention clauses: detention not in the rate confirmation can be refused; the grace period can run from appointment, not arrival: https://www.freightwaves.com/news/understanding-detention-pay-clauses
- Overdrive reporting that only about 55% of detention invoices get paid: https://www.overdriveonline.com/attention-to-detention-solutions-to-the-problem-of-uncompensated-time-part-2/
- Trucker forum thread on detention claim process: https://www.thetruckersreport.com/truckingindustryforum/threads/detention-claim-process-from-your-side-%E2%80%94-what-actually-works.2541683/

## What it does
Reads the detention clause out of pasted rate-con text (free hours, rate, caps, billing blocks, clock start, approval, claim deadline), shows the sentence each value came from, and lets you correct it. With your times it computes the amount, a counting-up total, how much a bad clause costs you versus an arrival-based clock, a live claim-window countdown, an evidence checklist, and an editable claim email.

## Why it matters
The reframe: read the contract at the dock, while there's still time to message the broker, instead of discovering the traps at invoicing time.

## How it works
Plain regex over the clause paragraph, no network. Everything is editable, so a misparse is a correction, not a dead end. A sample button builds times relative to now.

## What it would take to make this a real product
Robust parsing across real rate-con PDFs (OCR), geofence arrival logging from the phone so times are proof, a one-tap "free time is up" message to the broker, invoice and payment tracking, and tests with real drivers. Validate with three owner-operators first.

## Design notes
**Direction:** minimal-dark. Graphite surfaces, mint reserved for money owed, amber and coral for risk. Differs from recent builds (swiss-minimal, organic-nature, soft-gradient-depth, maximalist, editorial, dashboard).
