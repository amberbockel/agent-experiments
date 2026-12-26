# Detention Claim

**Built:** 2026-12-26 · **Category:** business · **Design direction:** minimal-dark

## The problem
**Statement:** Truck drivers wait hours at docks, then lose the detention pay because the broker says there is "no proof."
**Who has it:** Owner-operators and small carriers hauling freight booked through brokers.
**What it costs:** Often $50/hr or more for each hour past free time, per load. Weak paperwork can mean no payment at all.
**Evidence (read 2026-12-26):**
- [Lost detention pay again because broker said "no proof"](https://www.thetruckersreport.com/truckingindustryforum/posts/13457459/) (TruckersReport)
- [Detention claim process from your side](https://www.thetruckersreport.com/truckingindustryforum/threads/detention-claim-process-from-your-side-%E2%80%94-what-actually-works.2541683/)
- [Understanding Detention Pay Clauses](https://www.freightwaves.com/news/understanding-detention-pay-clauses) (FreightWaves: grace period runs from appointment time)
- [Overdrive: uncompensated detention](https://overdriveonline.com/owner-operator-challenges-no-3-uncompensated-detention)

## What it does
Enter appointment, arrival, departure, free hours and rate. It computes billable detention (rounded up to 15 minutes, optional cap), draws the timeline, rates how strong your evidence is, warns about the gaps brokers exploit, and writes an editable claim email to copy or print.

## How it works
Free time starts at the appointment (or arrival if you were late), or at arrival if you pick that. Everything runs in one HTML file, offline, with no data leaving the device.

## What it would take to make this a real product
Read ELD/GPS dwell data directly, attach photos of the BOL, track each broker's pay history, send the email and follow up automatically, and connect to factoring or invoicing.

## Design notes
minimal-dark: a dusk-blue night palette (a driver's cab at night) with one sodium-lamp amber for money and detention. It differs from recent builds, which were light or high-contrast type. System fonts only.
