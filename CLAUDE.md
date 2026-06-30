# CLAUDE.md

Guidance for Claude Code (and other AI assistants) when working in this repository.

## What this project is

A personal collection of **infant-nutrition references** for an 8-month-old who is
breastmilk-fed (expressed by bottle) and starting solids. It is a **content project, not a
software project** — there is no build system, no dependencies, no tests, and no server.
The deliverables are self-contained `.html` and `.md` files meant to be opened directly in a
browser or read as markdown.

## Files

```
nutrition/8-month-key-nutrients.md     reference: key nutrients + ranked food table + notes (plain markdown)
nutrition/8-month-key-nutrients.html   interactive version of the nutrient reference
meal-plan/30-day-porridge-plan.html    main deliverable: interactive 30-day porridge meal plan
README.md                              human-facing overview
CLAUDE.md                              this file
```

The nutrition reference is the **source of truth for which foods belong to which nutrient
group**. The 30-day plan is built from that food list — keep them consistent.

## How the 30-day plan is built (important context)

`meal-plan/30-day-porridge-plan.html` is a single file: inline CSS + vanilla JS, no
libraries. All content lives in **JS data arrays near the bottom of the file** and the page
renders itself from them. To change the plan, edit the data — not hand-written HTML.

Key data structures (in `<script>`):
- `days[]` — one object per day: `{d, base, title, ings:[[name, amount, roleKey]], allergens, newf, steps, note}`.
- `optFruit{}` — the daily optional sweet fruit per day number: `[name, amount, easesConstipation]`.
- `weeksMeta[]` — per-week heading, intro line, and banner notes.
- `notesData[]` — the "Things to note" accordions.
- Lookup maps: `R` (role labels), `SHOP`/`CAT`/`CATLABELS` (shopping list), `GROUP`/`GMETA` (food-group breakdown).

Rendering: `groupBreakdown()` derives the food-group servings, `shoppingHTML()` auto-builds
each week's grocery list from that week's ingredients, and the week loop renders cards →
modal on tap.

## Rules the plan must keep satisfying

When editing the meal plan, preserve **all** of these (they are the user's requirements):

1. **Food groups per day:** every day spans 4 groups — grains 1–2 servings, meat & alternatives ½, vegetables ½, fruit ½. Don't leave a day without a vegetable.
2. **Grain base:** rice ½ tbsp is the default; brown rice, oats, quinoa, and wholemeal bread rotate in for variety.
3. **Micronutrients:** every day covers all 7 — Iron, Zinc, Protein, DHA, Vitamin D, Iodine, Vitamin C.
4. **Variety cap:** no whole-food ingredient more than 3×/week. (A daily pinch of ground flaxseed — the natural omega-3/iron/fibre staple — is the one exception.)
10. **All-natural:** no fortified infant cereal. Iron from meat/egg/legumes (+ vitamin C), omega-3 from fish/egg/ground flaxseed, vitamin D from the daily drops. Vitamin D is shown in the modal as "daily drops" on non-fish/egg days via the computed `dayCoverage()`.
5. **New food:** at least one new headline food introduced each week (`newf`), badged on first appearance.
6. **Allergens:** ≥1 per week; introduced on a single watch-day, then rotated only 1–2× in later weeks after it's been introduced safely. Current order: Egg → Dairy → Wheat → Fish → Soy/Peanut.
7. **Sweet preference:** every day has an optional sweet fruit.
8. **Constipation:** dragon fruit (1–2×/week) plus prune/pear/papaya/kiwi on several "tummy-ease" days; these are flagged via `optFruit[...][2] === true`.
9. **Pairing:** plant-iron days include a vitamin-C food; keep dairy off the big iron + fish days (calcium blocks iron).

If a change would break one of these, surface the trade-off to the user rather than silently violating it.

## Conventions

- **Self-contained always.** No external CSS/JS/CDNs, no fonts to fetch, no build step. Everything must work offline by double-clicking the file.
- **Vanilla only.** Plain HTML/CSS/JS. Do not introduce frameworks, bundlers, or npm.
- **Edit data, not markup.** Add/adjust days, fruits, notes, etc. in the JS arrays; the render code handles the HTML.
- **Keep the two nutrition references in sync** with each other and with the food list the plan draws from.
- **Always keep the medical disclaimer** at the top of every deliverable. This is general
  guidance, not medical advice — never present it as definitive, and flag anything that
  should be checked with a pediatrician (allergen timing, supplements, constipation concerns).
- Match the existing tone: warm, practical, parent-facing, with emoji used sparingly as visual anchors.

## Verifying changes

There are no automated tests. To verify, **open the file in a browser** and check:
- The page renders with no blank sections (a JS error usually blanks the weeks/notes).
- The edited day's card and its tap-to-open modal show the new content correctly.
- Food-group breakdown, nutrient coverage, badges, and the week's auto-built shopping list look right.
- Filters (allergen / new / grain / tummy-ease) still toggle the right days.

A quick way to catch a syntax break is to open the browser devtools console and confirm there
are no errors after loading.
