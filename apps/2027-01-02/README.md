# Invoice Reprice

**Built:** 2027-01-02
**Category:** business
**One-liner:** Paste a supplier invoice and see which menu dishes slipped past your food cost target, with the smallest price change that fixes each.

## The problem
- **Statement:** Supplier prices change weekly, but menu costing lives in a spreadsheet that gets updated once, at opening. Owners find out a dish lost money months later.
- **Who has it:** Owners, chefs and kitchen managers of independent restaurants with 20 to 80 dishes and no costing software.
- **What it costs:** Every price move means manual edits across each recipe using that ingredient, so it rarely happens. Margins erode silently; the National Restaurant Association estimates average restaurant expenses rose 36% from 2019 to 2026.
- **Evidence (read 2027-01-02):**
  - [FSR Magazine: operators cost the menu at opening and never update it](https://www.fsrmagazine.com/fsr/sapore/how-cost-your-menu-maximum-profitability)
  - [WISK: retyping invoice lines into a spreadsheet days late](https://www.wisk.ai/blog/how-do-you-get-automatic-price-updates-from-restaurant-invoices)
  - [Restaurant365: static calculators need manual updates](https://www.restaurant365.com/blog/menu-cost-calculator-a-restaurant-owners-guide/)
  - [NRA cost pressure data](https://www.restaurant.org/research-and-media/research/restaurant-economic-insights/analysis-commentary/elevated-costs-continue-to-pressure-restaurant-profitability/)
  (Vendor sources are marketing; the pain point is consistent across them.)

## What it does
Reframes costing as a reaction to the invoice, not a separate spreadsheet project. Paste the invoice, and only the lines that changed ripple through every dish. It ranks dishes worst first, names the ingredient driving each, suggests the lowest half-dollar menu price that restores your target, flags steep jumps (over 8%) where trimming a portion may be better, and shows weekly dollars lost and recovered. "Save invoice prices as my new costing" makes the next invoice the new baseline.

## How it works
Vanilla JS, one file. Text parsing of invoice lines (last number is the price), exact-or-contains name matching, plate cost = sum(price x qty), suggested price = ceil(cost / target to $0.50). State persists in localStorage. Works offline; no network calls.

## What it would take to make this a real product
Photo/PDF invoice capture (on-device OCR), unit conversion (case, lb, oz), sub-recipes, POS sales import for real weekly volumes, multi-supplier comparison, and alerts.

## Design notes
Direction: **minimal-dark**. Ink-blue dark surfaces with a single sodium-amber accent reserved for price action; red/green only for margin state. The meter bars with a target tick make the problem readable at a glance. Differs from the last six builds (swiss, gradient, mono-type, dashboard, editorial, organic).
