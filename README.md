# REFRESH'D — Product Page Mockups & Fix Kit

## Published for review (claude.ai Artifacts, private until you share them)

- **Review hub (share this one):** https://claude.ai/code/artifact/6e2e6191-3ae3-4d90-9e1f-45266d15fb0d
- V1 Polished & Launch-Ready: https://claude.ai/code/artifact/4ef5aa23-cf6b-42cc-b64d-1ce10b190289
- V2 Bold Sour Energy: https://claude.ai/code/artifact/c6d30c86-f7f6-486e-ac98-d9114f38e4d5
- V3 Fruit Paper (editorial): https://claude.ai/code/artifact/553d87d4-0612-4964-90d8-d64186d0b2c0
- V4 Sticker Shock (brutalist): https://claude.ai/code/artifact/e24ee428-e307-4a1d-95b7-da76975a41b1
- V5 Sour Cinema (scroll story): https://claude.ai/code/artifact/4db8f778-15b0-4d66-b8c1-97abb744a3f2
- V6 Midnight Sour (dark luxe): https://claude.ai/code/artifact/07bafe86-b367-41a4-b223-3f9f6e134c98
- Suggested Fixes doc: https://claude.ai/code/artifact/8e4aa66c-632e-4822-acf8-a3f9fa4eee67

Deliverables for upgrading the REFRESH'D Shopify store product page
(*Sour Freeze-Dried Fruit — 6 Pack*, Shopify **Horizon** theme v4.1.1).

Generated 2026-07-05 from the store preview:
`https://7zydde79fzsx8ih8-74738466894.shopifypreview.com/products/sour-strawberries`
(note: preview links expire — the mockups are fully self-contained and work offline).

## Start here

1. **Open [`mockups/index.html`](mockups/index.html)** — the gallery page with live
   previews of all six mockups. Or open any mockup directly (double-click, no server needed):
   - [`product-page-v1.html`](mockups/product-page-v1.html) — **"Polished & launch-ready."**
     The current page refined: everything in it is realistically achievable in Horizon
     with theme settings + Custom CSS + a Custom Liquid block or two.
   - [`product-page-v2.html`](mockups/product-page-v2.html) — **"Bold sour energy."**
     Flavor-reactive animated background, 3D-tilt bag, pucker meter, confetti add-to-cart.
   - [`product-page-v3-editorial.html`](mockups/product-page-v3-editorial.html) — **"Fruit Paper."**
     Art-editorial magazine: chapters, figure captions, contact-sheet gallery,
     flavor selection as a table-of-contents index.
   - [`product-page-v4-brutalist.html`](mockups/product-page-v4-brutalist.html) — **"Sticker Shock."**
     Neo-brutalist candy shop: sticker badges, fight-card comparison, vending-machine
     flavor buttons, receipt-printing cart.
   - [`product-page-v5-scrollstory.html`](mockups/product-page-v5-scrollstory.html) — **"Sour Cinema."**
     Scroll-driven cinematic scenes from orchard to buy box, with chapter rail
     and count-up stat scene. No scroll-jacking; degrades gracefully.
   - [`product-page-v6-midnight.html`](mockups/product-page-v6-midnight.html) — **"Midnight Sour."**
     Dark neon luxe: aurora glows, glass cards, pedestal-lit bag, cursor spotlight,
     flavor dock that re-lights the whole scene.
   - In every mockup, click the **MOCKUP** pill (bottom-left) to toggle numbered
     annotation badges; v3–v6 annotations include a Shopify feasibility tag
     ([Theme settings] / [Custom CSS] / [Custom Liquid block] / [Concept]).
2. **Read [`SUGGESTED-FIXES.md`](SUGGESTED-FIXES.md)** — every issue found on the live
   preview, why it matters, and step-by-step where to fix it in Shopify admin.
   Includes the honest Shopify-limitations list and a suggested rollout order.

## Folder guide

| Path | What it is |
|---|---|
| `SUGGESTED-FIXES.md` | Master fix list + Shopify how-to + platform limitations |
| `mockups/index.html` | Gallery launcher with live previews of all six mockups |
| `mockups/product-page-v1.html` | Launch-ready mockup (Shopify-achievable) |
| `mockups/product-page-v2.html` | Bold concept mockup (aspirational) |
| `mockups/product-page-v3-editorial.html` | Art direction: editorial magazine ("Fruit Paper") |
| `mockups/product-page-v4-brutalist.html` | Art direction: neo-brutalist candy shop ("Sticker Shock") |
| `mockups/product-page-v5-scrollstory.html` | Art direction: cinematic scroll story ("Sour Cinema") |
| `mockups/product-page-v6-midnight.html` | Art direction: dark neon luxe ("Midnight Sour") |
| `mockups/assets/` | Bag renders, lifestyle shots, Inter fonts (pulled from your store CDN) |
| `copy/ingredients-nutrition.md` | Ingredients + FDA-style nutrition panel **template** — bracketed values must be replaced with your real label data before publishing |
| `copy/how-its-made.md` | Three drafts (short / medium / story) for the "How It's Made" accordion |
| `copy/shipping-returns.md` | Shipping & returns drafts — short accordion version + full policy-page version; `[confirm]` marks unknowns |
| `shopify/IMPLEMENTATION-NOTES.md` | What each snippet is and where it goes, in order |
| `shopify/custom-css.css` | Background upgrade + polish CSS for the theme editor (split into chunks — Shopify caps the theme-level Custom CSS field) |
| `shopify/comparison-table-block.liquid` | Fixed "60 Calories Gets You" comparison table as a Custom Liquid block, with count-up animation |

## Key facts baked into everything

- Brand tokens (extracted from the live theme): cream `#FAF1DF`, sage `#EEF1EA`,
  navy `#00358E` (hover `#003FA8`), punch pink `#E40046`, aqua `#59CBE8`, Inter 400/500/700.
- Pricing: one-time **$29.94** ($4.99/bag) · Subscribe & Save 15% **$25.44** ($4.24/bag).
- Anything invented for the mockups (nutrition numbers, review counts) is marked with **※**
  or `[brackets]` — replace with real data, never publish as-is.
