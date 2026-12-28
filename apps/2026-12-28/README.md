# Quiet Quotes

**Built:** 2026-12-28 · **Category:** business · **Visual direction:** modern-editorial

**One-liner:** Paste your unanswered HVAC and home-service estimates and get today's follow-up text for each customer, already written and timed.

## The problem

**Statement:** Home-service owners send estimates and then hear nothing. Following up on the right day, with something other than "just checking in", is a chore nobody does consistently.

**Who has it:** Owners and office managers of small HVAC, plumbing and roofing shops who quote from a truck and track jobs in a spreadsheet.

**What it costs:** Jobs that were winnable and quietly died. One HVAC owner in a contractor forum said they close only about 20% of replacement quotes. A vendor-cited survey claims follow-up on unsold estimates can add up to 15% in yearly revenue (vendor claim, not independent data).

**Evidence (read 2026-12-28, from search summaries):**
- Jobber community thread, "How do HVAC companies improve their quote conversion rate and follow up": https://community.getjobber.com/discussions/service-based-skilled-trades/how-do-hvac-companies-improve-their-quote-conversion-rate-and-follow-up-with-lea/10839
- ACHR News on being the first and last quote a homeowner gets: https://achrnews.com/articles/155337-how-to-be-first-and-last-quote-a-homeowner-gets
- Landscaping and field-service vendor posts on spreadsheet scheduling: https://arborgold.com/blog/landscaping/5-signs-your-landscaping-business-has-outgrown-spreadsheets/
- YC's 2026 wishlist asks founders to pick a trade such as HVAC and build a full-stack AI workforce for it: https://ycombinator.com/rfs

## What it does
Paste rows (customer, job, amount, date sent, follow-ups done) or add one by hand. The app sorts estimates into "send today" (biggest jobs first), "waiting" and "out of texts". Each due card has an editable text with a different angle per touch: confirm receipt, make it fit, give a reason to decide, ask one easy question, close the file politely. Copy it, mark it sent, and the next one schedules itself. Won and closed totals count up.

## How it works
A five-touch rhythm at 1, 3, 7, 14 and 30 days after the estimate was sent. Status comes from days since sent versus the next touch's day. Drafts are templates filled with your name, company, the customer's first name and the job. Everything lives in localStorage; there is no network, no dependency and no account.

## What it would take to make this a real product
Send texts directly through an SMS provider, import from Jobber, ServiceTitan or QuickBooks estimates, stop the sequence automatically when a customer replies, per-trade message libraries, and tracking which angle wins.

## Design notes
Direction: **modern-editorial**. A serif headline and large figures over a quiet sans, a heavy rule over a three-number summary strip, cool paper and deep ink with one pine action color and an ember color for overdue. Chosen because it was not used in the last six builds and suits a text-forward tool. One orchestrated moment: the header settles in and the dollar figures count up. Respects reduced motion.
