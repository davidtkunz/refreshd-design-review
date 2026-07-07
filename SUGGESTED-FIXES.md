# SUGGESTED-FIXES.md — REFRESH'D Product Page

**Master fix list for the Sour Freeze-Dried Fruit — 6 Pack page**
Theme: Shopify **Horizon v4.1.1** (unpublished preview) · Page: `/products/sour-strawberries`
Preview: https://7zydde79fzsx8ih8-74738466894.shopifypreview.com/products/sour-strawberries
Audited: 2026-07-05

**Companion files in this folder:**

| Path | What it is |
|---|---|
| `mockups/product-page-v1.html` | The **achievable target** — everything in it maps to a Horizon setting, Custom CSS, or a small Custom Liquid block |
| `mockups/product-page-v2.html` | The **concept** — heavier animation/layout ideas; cherry-pick, don't ship wholesale |
| `shopify/` | Ready-to-paste snippets: `custom-css.css` (background/accent layer — install via **Edit code**, see §3), `comparison-table-block.liquid` (self-contained Custom Liquid comparison table), `IMPLEMENTATION-NOTES.md` (which file goes where, in what order) |
| `copy/` | Final copy drafts — the three accordion bodies (`ingredients-nutrition.md` incl. bracketed nutrition TEMPLATE, `how-its-made.md`, `shipping-returns.md` incl. full policy-page version). Paste from here, not from this doc. FAQ answers and terms-of-service are **not drafted yet** |

> **Note on the two "where to fix" surfaces.** The buy box, comparison table, and "fun outside" sections are **custom sections** (`refreshd_buy_box`, `refreshd_us_vs_them`, `refreshd_fun_outside`), not stock Horizon sections. If a setting isn't exposed in the theme editor sidebar, the fix lives in **Online Store → Themes → ⋯ → Edit code** in that section's file. Everything below tells you which surface to use.

---

## 1. Critical before launch

| # | Issue | Exact text on page | Where it lives | Effort |
|---|---|---|---|---|
| 1a | Three accordion bodies are placeholder lorem | "Add your full ingredients list and nutrition facts here." etc. | Buy-box section settings / `copy/` | 15 min once copy is final |
| 1b | Heading rendered twice in comparison section | "Get your sour fix from actual fruit" ×2 visible | `refreshd_us_vs_them` section code | 5 min |
| 1c | "60CAL" stat badge is a cramped/overflowing blob | reads as "60CAL60 Calories Gets You" | `refreshd_us_vs_them` SVG icon | 10 min |
| 1d | No ingredients / Nutrition Facts anywhere — for a food product | (absent) | Metafields + accordion/gallery | 1–2 hrs incl. content |
| 1e | No return policy anywhere; footer legal popover has one lonely link | Popover contains only "Privacy policy" | Settings → Policies + footer | 30 min |

### 1a. Three placeholder accordion bodies

**What's wrong.** All three `<details>` accordions under the trust line ship with template filler that literally instructs the merchant:

1. **Ingredients & Nutrition:** "Real fruit, freeze-dried at peak ripeness, with a sour kick. **Add your full ingredients list and nutrition facts here.**"
2. **How It's Made:** "We freeze-dry real fruit slowly at low temperatures to lock in nutrients and create that signature crunch. **Add your story here.**"
3. **Shipping & Returns:** "Orders ship in 1–2 business days from Utah. **Add your full shipping and returns policy here.**"

**Why it matters.** These are the three questions a first-time buyer of a $30 food product actually opens. Shipping "Add your story here" to production reads as an abandoned store and torches trust at the exact moment of purchase consideration.

**The fix.** Replace all three bodies with the finished drafts in the **`copy/` folder** (one draft per accordion). The Ingredients & Nutrition body should also pull per-flavor data — see 1d.

**Where in Shopify:**
1. **Online Store → Themes → [Horizon draft] → Customize**
2. Top-center page picker → **Products → Default product** (the template this page uses)
3. In the left sidebar, click the **buy box section** ("Refreshd buy box" or similar). If the developer exposed the accordions as settings/blocks, edit the three title/body fields right there. **Save.**
4. If the text is *not* in the sidebar (hard-coded): **Online Store → Themes → ⋯ → Edit code** → open the buy-box section file (search the code editor for `rbb-acc` or `Add your story here`) → replace the three body strings → **Save**.

### 1b. Duplicated "Get your sour fix from actual fruit" heading

**What's wrong.** The string appears **three times** in the section markup: the visible `<h2 class="ruvt-heading">`, an `aria-label` on the scroll wrapper, and a `<caption class="visually-hidden">` inside the table. The section's own CSS never defines `.visually-hidden` (it only exists in the theme's external `base.css`), so whenever that stylesheet is delayed, absent, or renamed in a theme update, the caption paints and the heading shows **twice**, stacked.

**Why it matters.** Visible duplicate headings look broken; and even when the caption is hidden, screen readers hear the same phrase three times back-to-back (h2 → region label → table caption).

**The fix.** Make the section self-sufficient and de-duplicate the accessible names:

1. In **Edit code**, open the us-vs-them section file (search for `ruvt-heading`).
2. Add this to the section's own `{% style %}` / `<style>` block:
   ```css
   .ruvt-scroll .visually-hidden{position:absolute!important;width:1px;height:1px;
   padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}
   ```
3. Optional but cleaner: give the `<h2>` an `id` (e.g. `id="ruvt-h"`), change the scroll wrapper to `aria-labelledby="ruvt-h"`, and delete either the `aria-label` or the caption so the name exists once and is referenced, not copied.

*(Alternative if you don't want to touch code: the ≤500-char per-section Custom CSS box — select the section in the editor, scroll to **Custom CSS** — can hold the rule in step 2. And if you adopt the replacement table in `shopify/comparison-table-block.liquid`, this issue disappears entirely — it defines its screen-reader-only caption style inline.)*

### 1c. Misformatted "60CAL" stat label

**What's wrong.** Row 3's icon is an SVG circle (r=9) containing two raw `<text>` nodes — `60` at y=11.5 (font-size 6.5) and `CAL` at y=17.5 (font-size 4.2, letter-spacing 0.6) — with `font-family="inherit"`. The `CAL` line sits on the bottom edge of the circle, so the badge renders as a cramped **"60CAL"** blob, and copy extraction / some screen readers read the row as "60CAL60 Calories Gets You".

**Why it matters.** It's the hero stat of the whole comparison ("60 Calories Gets You… up to 30 pieces") and it's the one cell that looks visually broken.

**The fix** (in **Edit code**, same section file — search for `CAL`):
- Pull both text nodes up and shrink slightly: `60` → `y="10.8" font-size="6"`, `CAL` → `y="16" font-size="3.4" letter-spacing="0.4"`.
- Add `aria-hidden="true"` to the SVG (or at least both `<text>` nodes) so the adjacent `<span>60 Calories Gets You</span>` is the only accessible label.
- Simplest bulletproof alternative: delete `CAL`, keep a centered `60` at `y="14.2" font-size="7"`, `aria-hidden="true"` on the SVG.

Bigger alternative: `shopify/comparison-table-block.liquid` replaces the whole comparison table with a self-contained Custom Liquid block that has no SVG badge at all. If you adopt it, **remove the original section** (never ship two competing tables) and reconcile the piece counts first — the block uses Sour Patch Kids 5.4 while the live section shows ~6.5 (see `shopify/IMPLEMENTATION-NOTES.md`).

### 1d. No ingredients or Nutrition Facts — this is food

**What's wrong.** The Ingredients & Nutrition accordion is placeholder (1a) and no nutrition data exists anywhere on the page — while the marketing actively makes a calorie claim ("60 Calories Gets You up to 30 pieces").

**Why it matters.** US FDA food-labeling rules (21 CFR Part 101) require the Nutrition Facts panel and ingredient statement on the physical package, and the widely followed best practice for online food sellers is to **mirror the physical label on the product page** so customers see the same information before purchase. Note: small-business labeling exemptions generally do **not** apply once you make nutrient-content claims like a calorie count — which this page does prominently. (Not legal advice — confirm with counsel, but ship the panel either way; buyers of "no artificial dyes" products read labels.)

**The fix — structure it as metafields per flavor, don't hard-code:**

1. **Settings → Custom data → Products → Add definition:**
   - `custom.ingredients` — Rich text (the ingredient statement)
   - `custom.nutrition_facts` — File/Image (a photo or export of each bag's actual Nutrition Facts panel)
   - Because the six flavors are **variants** of one product, create these as **variant metafields** (Settings → Custom data → **Variants**) so each flavor carries its own label data. If you'd rather keep it simple, a single product-level rich-text field listing all six flavors' ingredients also works.
2. Fill them in per variant: **Products → Sour Freeze-Dried Fruit — 6 Pack → (variant) → Metafields**.
3. Render them:
   - **Stock-Horizon route:** in the theme editor, accordion/text blocks can bind to metafields via the **dynamic source** icon (the ⊕/database icon on the field). Dynamic sources bind most reliably to *product*-level metafields.
   - **Custom buy-box route (recommended here):** the buy box is already custom Liquid with per-flavor switching (`data-flavor`), so in **Edit code** render one ingredients/nutrition panel per variant from `variant.metafields.custom.*` and show/hide with the existing flavor-switch JS — exactly how the gallery already filters slides. (No ready-made Liquid snippet exists for this yet; both rendering options are walked through in `copy/ingredients-nutrition.md` §5.)
4. Also add each flavor's Nutrition Facts image as a gallery slide (tagged with `data-flavor`) so it's zoomable.

### 1e. No return policy details

**What's wrong.** The footer "Terms and Policies" popover contains exactly one link — "Privacy policy" — and the Shipping & Returns accordion is placeholder. There is no refund/return, shipping, or terms-of-service policy anywhere.

**Why it matters.** Returns policy is a top pre-purchase check for a new brand; its absence also weakens dispute/chargeback defense, and payment providers expect published policies.

**The fix:**
1. **Settings → Policies** → fill in **Return and refund policy**, **Shipping policy**, and **Terms of service**. A full shipping/returns policy draft is in `copy/shipping-returns.md`; for terms of service, start from the template Shopify provides in that settings screen. Saving auto-creates pages at `/policies/refund-policy`, `/policies/shipping-policy`, `/policies/terms-of-service`.
2. The footer policy list is fed by which policies exist — once saved, confirm they appear in the "Terms and Policies" popover (in **Customize → Footer**, check the footer section/block settings if any need toggling on, or add them to the footer menu at **Online Store → Navigation**).
3. Update the **Shipping & Returns accordion** (1a) with the human-readable summary — "Free US shipping over $40 · ships from Utah in 1–2 business days · [returns summary]" — plus a link to the full policy page.

### Also verify before launch (5-minute checks)

- **Subscriptions are actually wired.** The buy box *displays* "Subscribe & Save 15%", but subscriptions only function if a subscriptions app (e.g. the free first-party **Shopify Subscriptions** app) has created a selling plan and the form submits its `selling_plan` ID. Test: add via the Subscribe option and confirm the cart line says "every 30 days" (or similar). If it doesn't, the radio is cosmetic — that's a must-fix.
- **Variety Pack price path.** Variant JSON prices Variety Pack at **$31.94** vs $29.94 for single flavors. Confirm the flavor picker, purchase-type radios, per-bag math, ATC label ("Add to Cart — $25.44"), and sticky bar all update when Variety Pack is selected — and decide whether the H1 template `"Sour {flavor}"` producing **"Sour Variety Pack"** is the wording you want (consider special-casing to "Sour Variety Pack — All 5 Flavors" or just "Variety Pack").

---

## 2. High-impact improvements

### 2.1 Reviews / social proof — requires an app

There is zero social proof on the page. Note: **Shopify's own free Product Reviews app was sunset (May 2022)** — reviews now always mean a third-party app.

| App | Free tier | Notes |
|---|---|---|
| **Judge.me** | Yes — unlimited review requests on Forever Free | Best free tier; star ratings, photo reviews, rich snippets |
| **Loox** | No (14-day trial, then paid — Beginner $12.99/mo as of July 2026) | Photo/video-first, strong look for snack/CPG brands |
| **Okendo / Yotpo** | Limited/paid | Heavier, more upmarket |

**How to add:** install app → **Online Store → Themes → Customize** → app widgets appear as **app blocks** (add a star-rating block under the buy-box title, a reviews section between "Fun outside" and "You may also like") and/or **App embeds** (paintbrush sidebar → App embeds toggle). Seed it with 10–15 real reviews before launch — an empty widget is worse than none.

### 2.2 FAQ section

Common questions (Does it melt? Shelf life? Kids? How sour is sour? Allergens/facility?) currently have nowhere to live. In **Customize → Product template → Add section**, use Horizon's collapsible/accordion-style section (add one accordion row block per question), or extend the existing custom accordion pattern. **No FAQ draft exists in `copy/` yet** — write the Q&A first, matching the voice of the three accordion drafts there. Bonus: add FAQ schema later via a Custom Liquid block for rich results.

### 2.3 Sticky add-to-cart

Horizon has **built-in sticky buy buttons since v3.2.0** (Dec 2025; you're on 4.1.1) — look under the **Product information** section settings in the theme editor. Note the built-in bar reportedly ships **without a variant selector** (it adds whatever variant is already selected), which matters on a 6-flavor product. *However*, this page already ships a **custom sticky bar** inside the buy-box section (thumb + "Sour Strawberries" + $25.44 + button). **Pick exactly one.** Since the custom bar matches the custom buy box (flavor-aware price/label), keep it and leave the Horizon setting off — just test it updates on flavor + purchase-type changes.

### 2.4 Trust signals

- **Announcement bar:** none exists. In **Customize → Header group → Add section → Announcement bar**, add: "Free US shipping over $40 · Ships from Utah in 1–2 days". This is the single cheapest conversion win on the page.
- **Payment icons:** enable in the footer section settings (Customize → Footer) so card/Shop Pay/PayPal marks show.
- **Guarantee line:** a one-liner near the ATC ("Love it or we'll make it right — 30-day guarantee") once the returns policy (1e) exists to back it.
- **Social links:** the footer social-icons wrapper renders **completely empty**. Fill in the theme's social-media links (**Customize → Theme settings → Social media**, or the footer block's own fields — check current docs for where Horizon reads them from), or hide the block.

### 2.5 Per-flavor accent colors

The section already tags everything with `data-flavor`. Define one accent custom property per flavor (strawberry `#E40046`, grape violet, mango orange, pineapple gold, blueberry blue, variety = brand pink-red) and switch the accent variable on the flavor change the JS already performs. Chips, prices, check icons, and the gallery frame pick it up automatically. Ready-to-paste CSS is in `shopify/custom-css.css` (block 1 — hex values there are suggested starting points, not brand spec; verify the exact `data-flavor` attribute values in DevTools); `mockups/product-page-v1.html` demos it.

### 2.6 Quick copy & accessibility sweep (batch these in one Edit-code session)

| Fix | Detail |
|---|---|
| Brand casing in alts | All 39 gallery alts say "Infuz'd …" but the store brand is REFRESH'D. If Infuz'd is a deliberate sub-brand, keep it consistent; otherwise batch-rename alts on the product's media (**Products → [product] → Media → alt text**) |
| Table logo label | Comparison-table logo `aria-label="Refresh'd"` → "REFRESH'D" |
| Hashtag junk in alts | Search-result card alts read `"#strawberry Infuz'd sour strawberries pouch front"` — strip the `#flavor` tag prefixes |
| Trailing space | `<h3>You may also like </h3>` — trim |
| Eyebrow punctuation | "REAL FRUIT. REAL SOUR" → "REAL FRUIT. REAL SOUR." |
| Thumbnails | Empty `alt=""` + `aria-label="Show image N"` is acceptable, but "Show image N" tells a screen-reader user nothing — consider flavor-aware labels |

---

## 3. Background & visual polish — what Horizon can and can't do

Today the page is flat cream/sage/white. The mockups demo an upgraded treatment: soft gradient washes, a subtle grain texture, curved section dividers, per-flavor accent tinting. Here's exactly which tool delivers each layer:

### Tier 1 — Theme editor settings (no code, survives everything)

- **Color schemes** (Customize → paintbrush icon → Colors): flat colors only — background, text, buttons per scheme. You can create a "sage" scheme and alternate schemes per section for cheap visual rhythm. **No gradients in scheme colors.**
  - *Caveat:* some newer themes expose gradient pickers for specific background settings; Horizon's schemes are flat. Anything gradient here → Tier 2.
- **Section background images/video**: only where a given section's schema offers it (e.g. image-banner-type sections). The custom REFRESH'D sections have whatever their developer exposed — likely nothing, so backgrounds for those → Tier 2/3.

### Tier 2 — Theme-editor Custom CSS (no code files, but hard limits)

Two boxes exist (verified against Shopify docs):
- **Theme-level:** Customize → **Theme settings → Custom CSS** — limit **1,500 characters**
- **Per-section:** select any section → scroll to **Custom CSS** — limit **500 characters**, and only `@media/@container/@layer/@supports` at-rules; can't target the `shopify-section` wrapper

Good for: gradient washes (`background: linear-gradient(...)` on `body` or a section class), radial glow behind the bag, hover polish, per-flavor accent variables.

**Watch out:** URLs in these boxes are restricted to `https://cdn.shopify.com` — so the **grain texture as an inline `data:` URI may be rejected here**. If it is, upload the grain as a theme asset (Edit code → Assets) and reference the CDN URL, or move the rule to Tier 3.

### Tier 3 — Custom Liquid block / Edit code (full power, maintenance cost)

- **Custom Liquid** section/block (Customize → Add section/block → Custom Liquid): arbitrary HTML/`<style>`/`<script>`. Use for: curved SVG section dividers, scroll-triggered flourishes, FAQ schema JSON-LD. Content lives in theme settings, so it survives theme updates better than edited files.
- **Edit code** (a new asset like `assets/refreshd-custom.css` + one `{{ 'refreshd-custom.css' | asset_url | stylesheet_tag }}` line in `layout/theme.liquid`, or `{% style %}` inside the custom sections): unlimited CSS, data-URI grain, keyframe animations, and all the section fixes in §1. This is the layer that must be **re-applied after Horizon updates** (see §4).

### Mapping the mockups

| Effect in mockup | v1 (target) / v2 (concept) | Tier |
|---|---|---|
| Cream→white gradient page wash | v1 | 2 (theme Custom CSS) |
| Grain overlay | v1 | 3 (data-URI) or 2 with CDN-hosted texture |
| Curved dividers between sections | v1 | 3 (Custom Liquid SVG) |
| Per-flavor accent switching | v1 | 2 + existing `data-flavor` JS |
| Parallax bags / scroll-driven animation | v2 only | 3, and budget Core Web Vitals before shipping |

The gradient wash, grain, and per-flavor accents are ready to paste from **`shopify/custom-css.css`**, and a self-contained comparison-table block is in **`shopify/comparison-table-block.liquid`** — each file states its admin surface.

> **Install note for `custom-css.css`:** the file is ~8,600 characters and its grain layer is a `data:` URI, so it **cannot** go in the theme editor's Custom CSS box (1,500-char cap, URLs restricted to `cdn.shopify.com`). Install it via Tier 3: **Edit code → Assets →** create `refreshd-custom.css`, paste, then add `{{ 'refreshd-custom.css' | asset_url | stylesheet_tag }}` before `</head>` in `layout/theme.liquid` (full steps in the file's header). Individual short rules from it can still be copied into the editor boxes. No curved-divider snippet exists yet — build that as a Custom Liquid block (Tier 3).

---

## 4. Shopify limitations to know (the honest list)

1. **Checkout is not customizable on non-Plus plans** beyond branding: logo, colors, fonts, one/two-column layout, and optional form fields via **Settings → Checkout → Customize**. Custom fields, content blocks, and checkout-page apps/logic need Shopify Plus. The gradient/grain treatment stops at the cart.
2. **Subscriptions require an app.** "Subscribe & Save" UI is just UI until an app (free first-party **Shopify Subscriptions**, or Recharge/Skio/etc.) creates selling plans and the form submits them. Verify wiring (§1, "Also verify").
3. **Reviews require an app.** Shopify's first-party Product Reviews app was sunset in 2022; Judge.me has a genuine free tier (§2.1).
4. **Color schemes don't do gradients.** Theme-editor color settings are flat; gradients/grain/curves need Custom CSS or code — with the editor Custom CSS boxes capped at **1,500 chars (theme) / 500 chars (section)**, no `@import`, and URLs restricted to `cdn.shopify.com`.
5. **Heavy JS animation lives in Custom Liquid blocks or theme code** — there's no editor toggle for it, every added script competes for main-thread time, and it can hurt Core Web Vitals (LCP/INP), which affects both ads Quality Score and SEO. Treat v2 mockup effects as a budgeted line item, not default.
6. **Apps add script weight.** Each review/subscription/bundle app injects JS on every page. Audit with the theme editor's app-embeds list and remove anything unused; prefer one app per job.
7. **Preview links expire and IDs will change.** Public `*.shopifypreview.com` visitor links expire **~2 days** after creation (merchant preview links ~30 days) — don't put this URL in docs or emails. Also, `?variant=` numeric IDs and even the product handle change if products are re-created on the live store; re-grab final URLs at launch.
8. **Theme updates don't merge your code.** When Horizon ships an update, a theme with edited files won't auto-update — you add the new version and re-apply code changes (the custom sections, §1 fixes, `custom.css`) by hand. Theme-editor settings and Custom CSS boxes carry over in the update flow, and **metafields live at the store level so they always survive**. Keep every code customization mirrored in `shopify/` so re-applying is copy-paste.
9. **Email signup is Shopify-native but sending isn't automatic.** The footer form writes customers with marketing consent into **Customers** (segment: email subscribers). Configure double opt-in and consent settings under **Settings → Customer privacy / Notifications**, and actually send via the **Shopify Email** app (free tier: 10k sends/mo) or a connected ESP (Klaviyo etc.) — otherwise the list just accumulates.
10. **Custom sections are your responsibility.** The buy box / comparison / fun-outside sections are bespoke — Shopify support and Horizon updates won't fix or maintain them. Budget a re-test of flavor switching, sticky bar, and price labels after every theme or app change.

---

## 5. Suggested rollout order

Work top to bottom; each stage is shippable on its own.

- [ ] **1. Kill the placeholders** — paste final accordion copy from `copy/` (1a)
- [ ] **2. Publish policies** — Settings → Policies (returns/shipping/terms), confirm footer popover, update Shipping & Returns accordion (1e)
- [ ] **3. Ingredients & nutrition** — create metafields, fill per flavor, render in accordion + gallery slides (1d)
- [ ] **4. Code fixes in one Edit-code session** — duplicated heading (1b), 60CAL badge (1c), plus the §2.6 copy/a11y sweep
- [ ] **5. Verify commerce wiring** — subscription selling plan test order, Variety Pack pricing path, sticky-bar updates
- [ ] **6. Announcement bar + payment icons + social links** (§2.4)
- [ ] **7. Reviews app** — install Judge.me (free), seed 10–15 reviews, add star block + reviews section (§2.1)
- [ ] **8. FAQ section** — draft the Q&A (none exists in `copy/` yet), then build (§2.2)
- [ ] **9. Visual upgrade, v1 mockup** — gradient wash + grain + per-flavor accents via Custom CSS / `shopify/` snippets (§3 Tiers 1–2)
- [ ] **10. Concept features from v2** — curved dividers, scroll effects — only after measuring Core Web Vitals with everything above installed (§3 Tier 3)

---

### Verification notes & sources

Verified against current documentation (July 2026): theme-editor Custom CSS locations, character limits (1,500 theme / 500 section), and URL restrictions ([Shopify Help Center](https://help.shopify.com/en/manual/online-store/themes/theme-structure/extend/add-css)); non-Plus checkout customization scope ([Shopify Help Center — checkout style](https://help.shopify.com/en/manual/checkout-settings/customize-checkout-configurations/checkout-style)); Horizon built-in sticky add-to-cart since v3.2.0, released Dec 2025, no variant selector in the built-in bar ([Dawnify changelog write-up](https://dawnify.com/blogs/shopify/whats-new-in-shopifys-horizon-theme-version-3-2-0-five-new-sections-and-volume-pricing), [dev forums](https://community.shopify.dev/t/horizon-3-2-0-sticky-atc/27068)); visitor preview links expiring ~2 days / merchant ~30 days ([Digismoothie](https://www.digismoothie.com/blog/shopify-theme-preview), [Shopify community](https://community.shopify.com/t/extend-preview-link-expiration/112760)); Loox Beginner plan $12.99/mo ([Loox help center](https://help.loox.io/support/solutions/articles/501000162476-the-loox-beginner-plan)); Shopify Email 10,000 free sends per calendar month, then $1/1,000 ([Shopify Help Center — email pricing](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/shopify-messaging/email/pricing)); Horizon customization/upgradability practices ([Shopify Growth Services](https://growth-services.shopify.com/blogs/blog/how-to-safely-customize-the-horizon-theme-to-maintain-upgradability)).

Not independently verified (flagged in-line): the exact sidebar naming of Horizon's sticky-buy-button setting and announcement-bar section; whether Horizon accordion blocks accept *variant*-level (vs product-level) metafield dynamic sources; whether `data:` URIs pass the editor Custom CSS validator (docs restrict URLs to `cdn.shopify.com`, so assume they don't; fallback given). FDA labeling notes are best-practice guidance, not legal advice.
