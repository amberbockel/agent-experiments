# Fill the Chair

**Built:** 2026-12-12 · **Category:** business
**One-liner:** A patient cancelled. Rank your wait list against the empty slot and text the right three people in the same minute.

## The problem
**Statement:** When an appointment cancels, the front desk phones wait-list patients one at a time until someone says yes, and the slot often goes cold first.

**Who has it:** Front-desk staff and office managers at small dental, vet and physio clinics with a paper or spreadsheet wait list.

**What it costs:** An empty chair is lost revenue, and the hour of calling to fill it is time not spent on patients at the desk. The app has you enter your own slot value rather than assuming a figure.

**Evidence (read via web search on 2026-12-12; the article hosts themselves were not fetchable from the build sandbox, so this relies on the search excerpts):**
- DentistryIQ's guidance on cancellations advises calling a patient at once after a miss and retrying a week later, which is one-by-one, manual follow-up: https://www.dentistryiq.com/front-office/scheduling/article/16367917/handling-dental-patient-cancellations-and-no-shows
- A practice-ops vendor, Enterprise DNA, argues manual recall doesn't scale because staff are pulled toward urgent calls: https://enterprisedna.co/resources/guides/medical-stop-losing-money-cancellations

I found no first-hand forum thread tonight; talking to three front-desk staff would be the first step of real validation.

## What it does
Enter the opening (day, time, minutes, value). The app filters the wait list to people who actually fit (length, weekday, time window), ranks them, shows why, and writes a ready-to-send text for each. The top three are marked "Text now", because the non-obvious move is to text several people at once and let the first yes win, rather than calling sequentially. Tap "Said yes" and it writes the confirmation plus polite "taken" notes for the others. Skipped patients are listed with the reason.

## How it works
Hard filters: needs ≤ minutes free, free on that weekday, window covers the whole slot. Soft score: tight fit, urgent flag, days waiting (capped), past no-shows (penalty), visit value. Everything is editable and saved in `localStorage`. No network, no accounts; texts are copied to clipboard.

## What it would take to make this a real product
- Two-way SMS with HIPAA-appropriate handling and automatic "first YES wins" locking
- Sync with practice-management systems (Dentrix, Eaglesoft, ezyVet) for live cancellations and wait list
- Consent and opt-out management, per-state rules
- Learned reliability per patient, plus multi-provider and multi-room slots

## Design notes
Direction: **swiss-minimal**: white ground, black rules, one signal blue, Helvetica-style grotesque, flush-left grid, large type for the headline. Chosen because the last six builds used organic, soft-gradient, maximalist, editorial, dashboard and monochrome-type looks. Motion: counters, fit bars that grow, a pop on the winner panel; all disabled under reduced motion.
