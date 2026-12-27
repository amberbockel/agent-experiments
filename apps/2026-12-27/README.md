# Ratio Breaks

**Built:** 2026-12-27 · **Category:** business · **Visual direction:** organic-nature

**One-liner:** Enter your rooms and staff and get a break and lunch time for every teacher that never drops a classroom below its required adult-to-child ratio.

## The problem

**Statement:** A child care director has to give every teacher a break and a lunch while keeping each room at its legal ratio for the whole day. Breaks pile up at lunch, nap and pickup, which is exactly when the ratio is tightest.

**Who has it:** Directors and assistant directors of child care centers (and the floaters and directors who end up covering rooms).

**What it costs:** Time spent rebuilding the break chart on paper whenever someone calls out, and licensing risk when a room slips below ratio. Directors often end up covering rooms themselves.

**Evidence (read 2026-12-27, from search summaries of these pages):**
- Break coverage and transitions are the usual pinch points, and scheduling everyone's breaks together is a common mistake: https://www.childcareed.com/a/how-can-illinois-child-care-programs-cover-staff-breaks-and-always-stay-in-ratio.html
- Plan for roughly 20 to 30 percent extra staff hours to cover breaks, call-outs and transitions: https://www.tryplayground.com/blog/clasroom-ratios-deep-dive
- State sample staffing plans have the director covering teacher breaks at set times: https://dphhs.mt.gov/assets/ecfsd/childcare/STARS/Kits/1to2samplestaffingplan.pdf

The searches did not surface firsthand forum posts, so the pain is documented by vendors and licensing guidance rather than director quotes.

## What it does
Rooms (children, ratio, hours, optional nap ratio) and staff (room, shift) go in. Out come: a coverage timeline per room, a break chart per person with who covers each one, a cover list, plain-text copy and print. If the best placement still leaves a gap, it says which room, which minutes, and adds a float for that window in one tap.

## How it works
Time is cut into 5-minute slots. Each person gets break and lunch tasks with legal-ish windows (one break per 4 hours, lunch on shifts of 6+ hours, lunch start deadline editable). A greedy placement picks, for each task, the start that costs least, where cost penalizes slots with no spare adult, then four rounds of remove-and-replace local search improve it. Floaters (and optionally teachers with a spare adult) are assigned to deficit rooms with sticky assignments so nobody bounces between rooms. State saves to localStorage. No network, no dependencies.

## Make it a real product
Per-state ratio and break rule presets, day-by-day attendance and call-out handling, a text-message flow to send each person their times, qualification rules for who may be in which room, and a live mode that re-plans when someone is late.

## Design notes
Direction: **organic-nature**. Moss, fern and pond tones on lichen, leaf-shaped corner radii, rounded sans with a book serif. It was chosen because it was absent from the last six builds (minimal-dark, swiss-minimal, soft-gradient-depth, monochrome, dashboard, editorial) and suits a child care setting. One orchestrated moment: coverage bars grow in on load. Respects reduced motion.
