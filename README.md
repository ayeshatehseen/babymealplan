# 🍼 Baby Meal Plan

A small collection of self-contained, interactive HTML/Markdown references for feeding an
**8-month-old who is breastmilk-fed (expressed by bottle)** and starting solids.

> ⚠️ **Not medical advice.** Everything here is general nutrition information for planning
> only. Introduce allergens and any new food one at a time on a calm morning, and discuss
> your baby's individual needs (especially allergens, supplements, and constipation) with
> your pediatrician. Keep the daily 400 IU vitamin D drops going.

## What's inside

| File | What it is |
|------|------------|
| [`nutrition/8-month-key-nutrients.md`](nutrition/8-month-key-nutrients.md) | Plain-markdown reference: the key nutrients breastmilk can't fully cover at this stage, a ranked food table per nutrient, and prep/pairing/limit notes. |
| [`nutrition/8-month-key-nutrients.html`](nutrition/8-month-key-nutrients.html) | Interactive version of the above — tap a nutrient to spotlight its foods, search foods, sortable table, collapsible notes. |
| [`meal-plan/30-day-porridge-plan.html`](meal-plan/30-day-porridge-plan.html) | The main deliverable: an interactive 30-day daily porridge plan with recipes, methods, food-group servings, allergen schedule, and weekly shopping lists. |
| [`meal-plan/fridge-poster.html`](meal-plan/fridge-poster.html) | A pretty, print-ready one-page poster of the 30-day plan (A4 landscape) — open it and hit **Print / Save PDF** to stick on the fridge. |
| [`meal-plan/mobile.html`](meal-plan/mobile.html) | A phone-optimized app version: bottom tabs (Today / Days / Shop / More), a "Today" view that auto-shows the right bowl by date, full-screen recipes, and tappable shopping checklists. Open on your phone and **Add to Home Screen**. |
| [`baby-porridge-plan.html`](baby-porridge-plan.html) | **Share-ready single file** — the mobile app with an embedded app icon, ready to email/AirDrop to your phone and open offline. ~48 KB, no internet needed. |

## The 30-day porridge plan

A daily, balanced porridge built from the nutrient food list. Each day is one bowl spanning
**4 food groups** with baby-sized serving targets:

- 🍚 **Grains & alternatives — 1–2 servings** (rice / brown rice / oats / quinoa / wholemeal bread)
- 🍖 **Meat & alternatives — ½ serving** (meat / fish / egg / dhal / beans / tofu / dairy)
- 🥦 **Vegetables — ½ serving**
- 🍓 **Fruit — ½ serving** (a sweet fruit every day)

### Rules the plan follows
- **Rice ½ tbsp** is the default base; brown rice, oats, quinoa and wholemeal bread rotate in.
- Every day covers all **7 key micronutrients**: Iron, Zinc, Protein, DHA, Vitamin D, Iodine, Vitamin C.
- **No whole-food ingredient repeats more than 3×/week** (a daily pinch of ground flaxseed — natural omega-3/iron/fibre — is the one staple that may appear more often).
- **All-natural, no fortified cereal:** iron comes from meat/egg/legumes (+ vitamin C), omega-3 from fish/egg/ground flaxseed, and vitamin D from the daily drops.
- **1 headline new food introduced each week**, badged on first appearance.
- **≥1 allergen per week**, introduced on a single watch-day then rotated 1–2× once safe.
  Order: **Egg → Dairy → Wheat → Fish → Soy / Peanut**.
- **A sweet fruit every day** for the baby's sweet preference, with **dragon fruit + other
  constipation-easing fruits** (prune, pear, papaya, kiwi) on several "tummy-ease" days.
- Plant-iron meals are paired with a vitamin-C food; dairy is kept off the big iron days.

### Interactive features
- Tap any day for the full recipe, method, food-group breakdown, and nutrient coverage.
- Filter by allergen, new-food days, grain type, or 💩 tummy-ease days.
- Per-week **auto-generated grocery list** (with ×count) that always stays in sync with the recipes.
- Mark days done (saved in your browser), and a 🖨️ Print button for a fridge copy.

## How to use

These are **single, self-contained files** — no build step, no internet, no dependencies.

- **View:** double-click any `.html` file to open it in your browser.
- **Read the markdown:** open the `.md` file in any editor or markdown viewer.

## Project layout
```
meal_plan/
├── README.md
├── CLAUDE.md
├── nutrition/
│   ├── 8-month-key-nutrients.md
│   └── 8-month-key-nutrients.html
└── meal-plan/
    ├── 30-day-porridge-plan.html
    ├── fridge-poster.html
    └── mobile.html
```

## Ideas for next
- Consolidated whole-month master shopping list.
- Printable weekly shopping lists split into pantry vs. fresh.
- Age-progression plans (10-month, 12-month) with thicker textures and finger foods.
