# Creep Check

**Built:** 2026-12-11 · **Category:** business · **Design:** organic-nature

## The problem
**Statement:** Restaurant suppliers raise prices a few percent at a time without announcing it, and the increases hide inside invoices nobody has time to compare line by line.

**Who has it:** Owners, chefs and kitchen managers at independent restaurants and cafés.

**What it costs:** Money, not just time. Price drift and arithmetic errors can slip through an entire billing cycle. Operators often learn about increases only at inventory count or when the P&L arrives weeks later.

**Evidence** (vendor and trade pieces surfaced by search tonight, read as result snippets; the figures are vendor-sourced and unverified):
- Restaurant365, invoice management best practices: https://restaurant365.com/blog/best-practices-for-restaurant-invoice-management/
- QSR Magazine, finding food cost problems before count day: https://www.qsrmagazine.com/sponsored_content/catch-food-cost-problems-before-count-day/
- WISK, estimating vendor prices creeping up 2-3% a quarter: https://www.wisk.ai/blog/how-do-you-get-automatic-price-updates-from-restaurant-invoices

I did not find a first-hand operator forum thread in tonight's search, so the pain is documented by vendors rather than quoted from owners.

## What it does
Paste last week's invoice and this week's. It matches items by name, flags every price that rose beyond a tolerance you set, catches lines where quantity × price doesn't equal the total, and writes a credit-request email (friendly or firm) from the lines you keep checked. One click saves this invoice as next week's baseline.

## How it works
- Tolerant line parser: splits on commas, tabs or multiple spaces; reads `$` amounts as prices and bare numbers as quantities.
- Matching: normalized names (`24 ct` = `24ct`), then token-overlap similarity at 0.6 or higher.
- Extra paid = (new price - old price) × quantity. Arithmetic errors are counted separately.
- Everything runs in one HTML file. `localStorage` holds the baseline and your names. No network.

## What it would take to make this a real product
Photo and PDF invoice capture (on-device OCR), a per-vendor contract price list instead of last-invoice comparison, an automatic weekly digest, shared access for the bookkeeper, and sending the credit request through the vendor's own portal.

## Design notes
Direction: **organic-nature**, new in the last 7 builds. Herb green, lime and beet on pale sage, with leaf-shaped card corners and slow drifting blobs, chosen because the subject is produce and kitchens. It sits well apart from the recent swiss, editorial, dark and gradient builds. The one memorable element is the beet-colored overcharge number that counts up.
