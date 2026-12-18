# Label Maker for Home Bakers

**Built:** 2026-12-18 · **Category:** business · **Design:** swiss-minimal

**One-liner:** Enter your recipe in grams and get a cottage food label with ingredients in legal order, allergens called out, and a print-ready sheet.

## The problem

**Statement:** Home bakers selling under cottage food laws have to hand-build a compliant label for every product, and the rules are easy to get wrong.

**Who has it:** A home baker or cottage food seller (cookies, breads, jams) selling at farmers markets and online, labeling with a word processor and a sticker sheet.

**What it costs:** Time on every new recipe, plus real risk. Ingredients must be listed by weight, each major allergen must be named (sesame is now the ninth), some states want the specific tree nut named, and store-bought parts such as chocolate chips carry their own allergens. One study cited by university extension guidance found 70% of FDA-regulated allergen recalls from 2013 to 2019 were labeling errors.

**Evidence (read 2026-12-18):**
- State and extension guidance on cottage food allergen labeling, including the nine major allergens, "Contains" statements, naming tree nuts, and sub-ingredient allergens: https://portal.ct.gov/dcp/knowledge-base/articles/cottage-foods/how-to-label-allergens-for-cottage-food-products and https://www.nj.gov/health/cottagefood/requirements/labeling
- Illinois Extension on hard-to-label items like wedding cakes: https://extension.illinois.edu/cottage-food/food-labeling-and-placards
- Xero "Spreadsheet Tax" report (10 Dec 2026): small business owners average 11.9 hours a week in spreadsheets, so hand-built documents are a real time sink.

## What it does
Type or paste a recipe by weight. The label sorts ingredients heaviest first, detects allergens (including inside sub-ingredients you enter), names tree nuts, formats net weight in oz and g, adds your name, address and home kitchen statement, and prints a sheet of labels at true size. A checklist flags what is missing before you print.

## Why it matters
The tedious step, putting ingredients in weight order and scanning each one for allergens, is removed. The baker already weighs ingredients; the app does the rest.

## How it works
Single HTML file, vanilla JS, no network. Allergen detection uses keyword lists with guards (almond flour is not wheat, coconut milk is not dairy). Compound ingredients like chocolate chips prompt for sub-ingredients. Label type scales with container query units so preview and print match.

## What it would take to make this a real product
- Per-state rule packs with exact wording, size limits and allowed products, reviewed by someone who knows the law.
- A saved recipe library, batch scaling, and exact label-sheet templates for common sticker brands.
- A larger ingredient database with branded products' sub-ingredients and allergen advisory statements.
- Nutrition facts for states and sales volumes that require them.

## Design notes
**swiss-minimal:** white paper, black type, one international-orange point of view (shadow, focus ring, warnings), a single grotesque sans, hard rules, a left-aligned grid. The label itself is the hero and borrows the same system, so the tool looks like its output. It differs from the last six builds (organic, soft-gradient, dashboard, editorial, monochrome, dark).

Not legal advice. Check your state's cottage food rules.
