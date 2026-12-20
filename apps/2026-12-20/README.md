# Appeal Packet

**Built:** 2026-12-20 · **Category:** business · **Design:** high-contrast-type

## The problem
**Statement:** When an insurer denies a physical therapy claim, someone has to decide whether to fix it, appeal it or drop it, then write the paperwork. Small clinics skip the hard ones.

**Who has it:** Billing staff and owners at small, independent PT clinics.

**What it costs:** WebPT estimates about $29 to rework a denied claim (two extra touches, about 30 minutes), and $25 to $117 depending on the setting. An APTA survey reports many clinics spend 30+ minutes of staff time preparing a single appeal. A vendor blog claims nearly half of denied PT claims are never appealed; that figure is unverified, so treat it with caution.

**Evidence (read 2026-12-20):**
- [WebPT: The true cost of a denied claim in your PT practice](https://webpt.com/blog/the-true-cost-of-a-denied-claim-in-your-pt-practice)
- [WebPT: Undoing denials, claim rejections and appeals](https://www.webpt.com/blog/undoing-denials-managing-claim-rejections-and-appeals-in-pt-billing)
- [APTA administrative burden infographic](https://www.apta.org/siteassets/pdfs/advocacy/apta-impact-administrative-burden-pt-services-infographic-2025.pdf)
- [Xero Spreadsheet Tax survey, Dec 2026](https://www.xero.com/media-releases/spreadsheet-tax/) (general small-business admin load)

## What it does
Pick a denial code (CO-4, 16, 18, 22, 29, 45, 50, 97, 109, 119, 151, 167, 197, 252). For codes where the answer depends on a fact, one yes/no question routes you: fix and resubmit, ask for reconsideration, appeal, or adjust off. It then shows a live deadline countdown, a net-of-effort figure, numbered steps, an attachment checklist and an editable letter or corrected-claim cover note with bracketed blanks.

## Why it matters
The non-obvious part is the first decision. Most tools write an appeal. Many denials need a corrected claim, and some should not be chased at all. If the claim pays less than the work costs, the verdict flips to "Adjust it off."

## How it works
Single HTML file, vanilla JS, no network. A table of denial codes holds the route, gate question, steps, documents and letter paragraph. Deadlines are date input plus window days. Clinic details persist in localStorage only.

## Technical notes
- Windows (180/180 commercial, 365/120 Medicare, 365/90 Medicaid) are typical defaults, editable. The contract and denial letter govern.
- Reconsideration ($60) and appeal ($117) costs are this tool's estimates inside WebPT's range. Resubmit uses $29.
- Not legal or billing advice. Use claim and member IDs, never patient names.

## What it would take to make this a real product
Import 835/ERA files so codes and amounts fill automatically; a payer rules library with real filing and appeal windows; letter templates reviewed by a billing specialist; a denial-pattern dashboard by code and payer; an HIPAA-compliant hosted version with a BAA.

## Design notes
**high-contrast-type**: black on white, giant tight-tracked Helvetica-style headline, one electric blue shadow, alarm orange only when a deadline is within 14 days. Chosen because the verdict is a single word the user needs to read in a second. It differs from the recent dark, editorial, gradient, dashboard and organic builds.
