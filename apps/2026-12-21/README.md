# 1099 Sort

**Built:** 2026-12-21 · **Category:** business · **Design:** modern-editorial

**One-liner:** Paste what you paid contractors in 2026 and get the 1099-NEC filing list, who to chase for a W-9, and the 24% backup withholding you may owe.

## The problem
**Statement:** The 1099-NEC threshold rose from $600 to $2,000 for 2026 payments, so last year's contractor list is now wrong. Small businesses must sort every payee (who gets a form, who is exempt, who never sent a W-9) before the February 1, 2027 deadline.

**Who has it:** Owners and part-time bookkeepers at small businesses (trades, studios, agencies, shops) who pay a mix of freelancers, LLCs, corporations and card vendors.

**What it costs:** Missing W-9s mean backup withholding at 24% on those payments, plus late or incorrect information-return penalties. Owners also lose hours chasing people in January.

**Evidence (read 2026-12-21):**
- [1099-NEC: what it is and the 2026 rules](https://www.jim.com/blog/1099-nec): $2,000 threshold for 2026 payments.
- [Vendor won't send a W-9? 3 steps before your 2026 forms are due](https://www.resourcefulfinancepro.com/articles/steps-to-get-w-9-for-year-end/): file anyway with a blank ID, backup withhold, document your requests.
- [Xero "Spreadsheet Tax" survey](https://www.xero.com/us/media-releases/spreadsheet-tax/): owners average about 11.9 hours a week in spreadsheets, and 4 in 5 catch or make errors.

## What it does
Paste "name, amount" lines. Keywords (card, LLC, inc, attorney, rent, supplies, w9) are picked up, and every row stays editable. The app sorts payees into Ready to file, File now and chase the W-9, Close to the line, and No form needed, each with a plain-language reason. It copies a W-9 request text per payee and a CSV filing sheet.

## Why it matters
It replaces the January scramble with a ten-minute sort, and it catches the threshold change that most year-old checklists miss.

## How it works
Single-file vanilla HTML/JS, offline, no network calls. Rules in `judge()`: goods are skipped; rent goes to a 1099-MISC note; card or network payments go to the 1099-K; corporations are exempt except attorneys; services under $2,000 are skipped (or flagged within 40% of the line); services at or over $2,000 are filed, and chased if there is no W-9. State is kept in localStorage. This is a sorting aid, not tax advice.

## What it would take to make this a real product
Import directly from QuickBooks, Xero and bank CSVs; collect W-9s through a secure link with TIN matching; e-file to the IRS and state programs; track backup withholding deposits (Form 945); handle state thresholds and prior-year rules.

## Design notes
Direction: **modern-editorial**. A cool paper-grey sheet, ink-black type and a single cobalt accent, with a serif headline and numerals set against a system sans UI. The scoreboard is three rules with large counting numerals. It differs from the recent dark, swiss and gradient builds, and it avoids cream paper and card-chrome defaults.
