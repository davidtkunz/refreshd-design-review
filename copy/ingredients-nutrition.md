# Ingredients & Nutrition — accordion copy draft

> ## ⚠️ COMPLIANCE — READ BEFORE PUBLISHING
> **Every value below in [brackets] is a TEMPLATE placeholder, not real data.**
> Nutrition facts and ingredient lists on a food product page are label claims. Before this
> goes live, replace every placeholder with the values from your **actual product label /
> lab analysis** (the same panel printed on the bags). Ingredients must be listed in
> **descending order by weight**, and the panel must match FDA nutrition-labeling format
> (21 CFR 101.9). The "strawberry example" further down is a **made-up illustration of
> formatting only** — do not publish it. If any placeholder or ※ mark is still visible,
> the page is not ready.

---

## 1. On-brand intro line (paste above the ingredients list)

> Real fruit, harvested ripe and infuz'd with sour to the core. That's the list. Well — almost. Here's the whole thing:

Alternate (shorter):

> Shaped like real fruit. Made of real fruit. Here's exactly what's in the bag:

---

## 2. Ingredients list — TEMPLATE (replace with your real label)

**Sour Freeze-Dried [Flavor]**

> **Ingredients:** [Fruit — e.g., Strawberries], [Cane Sugar ※confirm], [Citric Acid ※confirm], [Malic Acid ※confirm], [Natural Flavor ※confirm — delete any line not on your printed label, add any that are].
>
> **Allergen statement:** [confirm — e.g., "Made in a facility that also processes tree nuts." Only include what is true for your facility. If there is no shared-allergen risk, omit.]

Rules of thumb when you fill this in:

- Copy the printed bag label **verbatim** — same order, same names.
- The badges on the page (Real Fruit · No Artificial Dyes · Vegan · Gluten-Free) must all be defensible from this list. ※confirm each badge against the final formula.
- One list **per flavor** — see the per-flavor note below.

---

## 3. Nutrition Facts — FDA-style TEMPLATE (per 2 oz bag)

Replace every `[ ]` with your lab/label values. Delete this template header before publishing.

```
Nutrition Facts
[1] serving per container          ※confirm — is one 2 oz bag one serving?
Serving size    [1 bag (57g)]
--------------------------------------------
Amount per serving
Calories                          [   ]
--------------------------------------------
                              % Daily Value*
Total Fat [ ]g                        [ ]%
  Saturated Fat [ ]g                  [ ]%
  Trans Fat [ ]g
Cholesterol [ ]mg                     [ ]%
Sodium [ ]mg                          [ ]%
Total Carbohydrate [ ]g               [ ]%
  Dietary Fiber [ ]g                  [ ]%
  Total Sugars [ ]g
    Includes [ ]g Added Sugars        [ ]%
Protein [ ]g
--------------------------------------------
Vitamin D [ ]mcg  [ ]%   ·   Calcium [ ]mg  [ ]%
Iron [ ]mg  [ ]%          ·   Potassium [ ]mg  [ ]%
[Vitamin C [ ]mg  [ ]%  — optional voluntary nutrient]
--------------------------------------------
*The % Daily Value (DV) tells you how much a nutrient in a
serving of food contributes to a daily diet. 2,000 calories
a day is used for general nutrition advice.
```

**Consistency check:** the comparison table on the page claims "60 calories gets you up to
30 pieces." Once you have real panel data, verify that the math (calories per bag ÷ pieces
per bag) still supports that claim, or update the table. ※confirm

---

## 4. Per-flavor variant note — with a filled-in EXAMPLE

Each flavor needs its own ingredients list + panel. **The strawberry block below is an
EXAMPLE of what "done" looks like — the numbers are plausible-sounding inventions, NOT
lab data. Do not copy them to the live page.**

> ### EXAMPLE ONLY — Sour Strawberries (fabricated values for formatting reference)
>
> **Ingredients:** Strawberries, Cane Sugar, Citric Acid, Malic Acid.
>
> ```
> Nutrition Facts — EXAMPLE, NOT REAL DATA
> 1 serving per container
> Serving size    1 bag (57g)
> Calories        210
> Total Fat 0.5g (1%) · Sat Fat 0g (0%) · Trans Fat 0g
> Cholesterol 0mg (0%) · Sodium 5mg (0%)
> Total Carb 50g (18%) · Fiber 6g (21%)
> Total Sugars 40g · Incl. 14g Added Sugars (28%)
> Protein 2g
> Vitamin D 0mcg (0%) · Calcium 40mg (4%)
> Iron 1mg (6%) · Potassium 420mg (8%)
> ```
>
> ※ EXAMPLE values invented for layout only. Replace with your lab panel.

Repeat for: Grapes, Mangos, Pineapples, Blueberries. For the **Variety Pack**, either list
all five (collapsed sub-sections work well) or link: "Each flavor's full panel lives on its
own bag — and right here: [links]."

---

## 5. How to add this in Shopify

Two good options on the Horizon theme:

**Option A — edit the accordion body directly (fastest).**
Online Store → Themes → **Customize** → open the product template ("Products → Default
product") → click the buy-box section → the "Ingredients & Nutrition" accordion block →
replace the placeholder body text with the copy above. Rich text only; use the `<pre>`-style
panel sparingly — a simple bulleted or two-column layout reads better in a narrow accordion.

**Option B — product metafields (best for per-flavor data).**
Settings → Custom data → Products → add definitions like `custom.ingredients` (rich text)
and `custom.nutrition_facts` (rich text or JSON), fill them per product/variant, then in the
theme editor connect the accordion body to the metafield via "Connect dynamic source"
(the small icon next to eligible text settings — check current Shopify docs if you don't see it).
This keeps copy out of the template so each flavor shows its own panel automatically.
