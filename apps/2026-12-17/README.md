# Last Bell

**Built:** 2026-12-17 · **Category:** business · **Design:** organic-nature

**One-liner:** Tap each child out at the door and the late-pickup fee, the family total and the parent message are already done.

## The problem
- **Statement:** Late-pickup fees go unbilled because nobody wrote down the exact minute.
- **Who has it:** Home daycare providers and small-center directors, who are also the person standing at the door at closing time.
- **What it costs:** Unbilled late fees (commonly $5–$10 a day or $1–$5 a minute), plus awkward after-the-fact conversations when the time is disputed or forgotten.
- **Evidence (read 2026-12-17):** Procare notes the biggest reason providers don't collect late fees is that they forget the exact time by invoice day ([procaresoftware.com](https://www.procaresoftware.com/blog/how-to-set-and-actually-collect-late-payment-fees-at-your-daycare/)). Brightwheel calls tracking late fees and extras a top billing headache ([mybrightwheel.com](https://mybrightwheel.com/blog/how-to-manage-daycare-billing)). Penn State Extension shows per-minute fee structures ([extension.psu.edu](https://extension.psu.edu/programs/betterkidcare/early-care/tip-pages/all/late-fees)).

## What it does
- **At the door:** a live clock counts down to closing. One tap on "Sign out" stamps the minute, applies grace, per-minute rate and daily cap, and shows the fee instantly. Times are editable.
- **Statements:** a weekly list grouped by family, a "waive this one" checkbox for kindness, and a copy-ready itemized text message.
- **Policy:** closing time, grace, rate, cap, children and families (all editable). A sample week is available.

## Why it matters
Reframe: instead of a form you fill out later, the record is a side effect of the thing you already do at pickup. The fee is figured before the parent is out the door.

## How it works
Single HTML file, vanilla JS, no network. Data lives in `localStorage` on the device. Fee = 0 within grace; otherwise `min(cap, minutes past closing × rate)`.

## What it would take to make this a real product
Multi-device sync and staff accounts; parent-signed policy acknowledgment; sending texts and invoices through a billing integration (Brightwheel, Procare, Stripe); per-family custom rates; a tablet kiosk mode; and legal review of fee language by state.

## Design notes
**organic-nature**: forest green, mist and sunflower, a serif headline over a rounded sans, soft glows. The previous six builds were gradient, dashboard, editorial, monochrome, dark and Swiss, so this moves to a calm green-led palette with a single sunflower accent used only for the "act now" moments.
