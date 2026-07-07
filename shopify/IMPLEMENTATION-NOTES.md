# REFRESH'D — Implementation Notes (one page)

What each file is, where it goes in Shopify admin, and the order to do it in.

## The files

| File | What it is | Where it goes in Shopify |
|---|---|---|
| `copy/ingredients-nutrition.md` | Intro line + ingredients-list draft + FDA-style nutrition-facts **TEMPLATE** (placeholders in [brackets]; strawberry block is a marked EXAMPLE) | Product template → buy-box section → "Ingredients & Nutrition" accordion body (or product metafields — instructions in the file) |
| `copy/how-its-made.md` | 3 alternative drafts (short / medium / story-rich); [confirm] flags on assumed facts | Product template → buy-box section → "How It's Made" accordion body — pick ONE draft |
| `copy/shipping-returns.md` | 2-sentence accordion version + full policy-page version | Accordion version → "Shipping & Returns" accordion body; full version → **Settings → Policies** (Shipping policy + Return and refund policy) |
| `shopify/custom-css.css` | Storewide background upgrade: layered fruit-tone glows over cream, SVG grain, section band helpers, table hover polish, per-flavor accent variables | **Online Store → Themes → ⋯ → Edit code → Assets** → new `refreshd-custom.css` asset + one `stylesheet_tag` line in `layout/theme.liquid` (instructions in the file header). The theme editor's Custom CSS field is capped at ~1,500 characters — this file won't fit there |
| `shopify/comparison-table-block.liquid` | Self-contained "60 Calories Gets You" table with count-up animation + row hover (HTML/CSS/JS inline, no external requests) | Product template → **Add block → Custom Liquid** → paste whole file |
| `shopify/IMPLEMENTATION-NOTES.md` | This page | Nowhere — reference only |

## Order of operations

1. **Replace placeholders first.** Search all three `copy/` files for `[confirm`, `[brackets]`, and `※`. Fill in real values (lab nutrition data, flat shipping rate, support email, claim confirmations). **Nothing ships while a placeholder survives** — the nutrition template especially is a food-labeling compliance item.
2. **Settings → Policies.** Paste the full shipping/returns policy version. This feeds checkout links and fills out the footer "Terms and Policies" popover (currently Privacy-only).
3. **Theme editor — accordions.** Customize → product template → buy-box section → replace all three placeholder accordion bodies ("Add your ... here.") with the finished copy.
4. **Code editor — Custom CSS.** On a duplicate theme: Edit code → Assets → new `refreshd-custom.css` → paste the file → add the `stylesheet_tag` line to `layout/theme.liquid` (exact line in the file's header comment). Don't use Theme settings → Custom CSS for the full file — Shopify caps that field at ~1,500 characters (~500 per section). Preview on desktop AND mobile; if a rule misses, find the real class in DevTools.
5. **Theme editor — comparison block.** Add block → Custom Liquid → paste `comparison-table-block.liquid`. Then reconcile numbers: the block uses Sour Patch Kids **5.4** per the fixed spec, the existing "US VS THEM" section shows **~6.5** — confirm against real labels and keep only ONE comparison table on the page.
6. **Save to a duplicate theme first** (Themes → ⋯ → Duplicate), check the preview link, then publish.

## Watch-outs

- Don't invent certifications or facility claims — everything assumed is flagged `[confirm]` in the copy files.
- The "60 calories = up to 30 pieces" claim must stay consistent with the final nutrition panel (check the math once lab data is in).
- Per-flavor accent colors in the CSS are suggested starting points, not brand spec.
- Admin paths here are as of July 2026; Shopify occasionally relabels buttons (e.g. "Customize" vs "Edit theme"). If a path doesn't match, check current Shopify docs rather than forcing it.
