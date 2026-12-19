# Turn Sheet

**Built:** 2026-12-19 · **Category:** business · **Design direction:** minimal-dark

**One-liner:** Paste your short-term rental booking calendars and get each cleaner's day, the fewest cleaners that make every check-in, and a text ready to send.

## The problem

**Statement:** When one guest checks out and the next checks in the same day, a host or cleaning coordinator has only a few hours to clean, and nobody can easily tell how many cleaners that takes.

**Who has it:** Hosts and cleaning coordinators running two or more short-term rentals (Airbnb, Vrbo), usually coordinating freelance cleaners by text and spreadsheet.

**What it costs:** Missed same-day turns mean guests arrive to unfinished rooms, which costs reviews and refunds. Standard turnovers run about $150 to $300 each, and a second cleaner called in late costs more.

**Evidence (read tonight):** Vendor guides on turnover operations describe the same-day turn as the hardest case and the spreadsheet-and-texting workflow as breaking down:
- Guesty: https://www.guesty.com/blog/automate-str-turnover-scheduling/
- Properly: https://getproperly.com/blog/how-to-manage-multiple-airbnb-cleaners (host must manually notice the gap, text a backup, and update the spreadsheet)
- Hostfully: https://www.hostfully.com/blog/vacation-rental-turnover-cleaning/

These are vendor sources, not a practitioner thread. I read them through search summaries only, and could not open the pages directly. Trend context: YC's 2026 batches include many vertical-AI back-office tools for small operators (for example Kebra, for field technicians' dispatch and paperwork).

## What it does
- Reads `.ics` calendar text (or a file) per listing and finds every checkout and whether the next guest arrives the same day.
- Reframes the question: you don't pick how many cleaners you have, it tells you the minimum needed for a given day, then assigns jobs with drive time between listings.
- Shows a timeline per cleaner with arrival deadlines, flags tight and late jobs, and says what to ask a guest when a clean can't fit (the latest checkout that works).
- A 14-day strip shows turns per day, same-day turns, and days needing 2+ cleaners.
- Writes one ready-to-copy text per cleaner.

## What it would take to make this a real product
- Live calendar sync from iCal URLs (needs a small server, since browsers block cross-origin calendar fetches).
- Sending the texts through SMS and collecting confirmations.
- Cleaner skills, home bases and pay rates; guest early check-in or late checkout requests.
- Learning real clean durations from "done" check-ins, and bringing in same-day laundry constraints.

## How it works
Vanilla JS, single file, no network. ICS parsing handles folded lines, all-day and timed events, and ignores "Not available" blocks. A greedy earliest-finish scheduler sorts jobs by deadline (check-in time for same-day turns, the crew's stop time otherwise) and is run for 1..N cleaners until no job is late. State persists in localStorage.

## Design notes
**minimal-dark**: deep sea-slate surfaces, one seafoam accent, amber and coral reserved for tight and late. The single memorable element is the oversized light-weight cleaner count. It differs from recent builds (swiss, organic, gradient, dashboard, editorial, monochrome light). Honors reduced motion, 44px targets, 375px layout.
