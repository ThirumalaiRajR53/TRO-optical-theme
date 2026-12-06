# TRO Optical — Client Handover Guide

**Store:** The Rajhan Opticals (TRO), Chennai · Est. 1956
**Platform:** Shopify (Online Store 2.0 theme, "TRO Optical" — "Heritage Luxury Glass" redesign)
**Who this is for:** the team that will run the store day to day — adding products, managing stock/warehouse, tagging, collections, orders.

> **How to use this guide.** Part 1–3 are what you need every day. Part 4 is the **tag bible** — read it before you add your first product. Part 5 onward are how-tos and reference. Anything marked **🛠 Developer** needs a code change; everything else you can do yourself in Shopify Admin.

---

## Contents

1. [The 60-second overview](#1-the-60-second-overview)
2. [How the store is built (what controls what)](#2-how-the-store-is-built-what-controls-what)
3. [Golden rules (read once, remember forever)](#3-golden-rules)
4. [**Tags — the complete guide**](#4-tags--the-complete-guide)
5. [Metafields — product data fields](#5-metafields--product-data-fields)
6. [How-to: add a contact lens](#6-how-to-add-a-contact-lens)
7. [How-to: add an eyeglass frame](#7-how-to-add-an-eyeglass-frame)
8. [How-to: add sunglasses, reading glasses, accessories](#8-how-to-add-sunglasses-reading-glasses-accessories)
9. [Eyeglass lens packages (the lens wizard)](#9-eyeglass-lens-packages-the-lens-wizard)
10. [Collections, menus and brands](#10-collections-menus-and-brands)
11. [Filters and the "Find Your Best Match" quiz](#11-filters-and-the-find-your-best-match-quiz)
12. [Warehouse & inventory management](#12-warehouse--inventory-management)
13. [Processing orders: reading prescriptions](#13-processing-orders-reading-prescriptions)
14. [Homepage & look-and-feel (no code)](#14-homepage--look-and-feel-no-code)
15. [Things that need a developer](#15-things-that-need-a-developer)
16. [Troubleshooting](#16-troubleshooting)
17. [Cheat sheets](#17-cheat-sheets)
18. [Known issues and decisions still open](#18-known-issues-and-decisions-still-open)
19. [Handover checklist](#19-handover-checklist)

---

## 1. The 60-second overview

The store sells four kinds of things, and each one has a different buying experience:

| Product kind | What the customer sees | Controlled by |
|---|---|---|
| **Contact lenses** | A prescription box on the product page: Left/Right eye → power → number of boxes | **Tags** + `power_values` metafield |
| **Eyeglass frames** | Clicking *Add to cart* opens a 3-step lens wizard (Power type → Lens package → Prescription) | **Tag** `no-boxes` |
| **Sunglasses, reading glasses, solutions, cases** | Normal *Add to cart* | No tags needed |
| **Everything** | Filters, frame-shape pills, brand pages, "Find Your Best Match" quiz | **Metafields**, **Vendor**, **Collections** |

**The single most important idea:** *tags are switches.* A product's tags decide which buying experience it gets. A wrong or misspelled tag means a contact lens that can be bought with no prescription box, or a frame that skips the lens wizard.

---

## 2. How the store is built (what controls what)

| Thing you set in Shopify | Where | What it controls on the website |
|---|---|---|
| **Tags** | Product → Tags | Which buying experience (prescription box / lens wizard / plain), the "call ahead" stock badge, and the Contact Lens menu sub-pages |
| **Vendor** | Product → Vendor | The **Brands** menu, brand tiles, vendor filter, quiz "preferred brand" |
| **Collections** | Products → Collections | Every category page, menu link, homepage rail (New Arrivals, Best Sellers) |
| **Metafields** (`custom.*`) | Product → Metafields | Spec tables, filters (gender, shape, colour, rim type), the quiz, prescription ranges |
| **Variant options** (`Color`, `Pack Size`) | Product → Variants | Colour dots on product cards, pack-size handling |
| **Inventory** | Product → Inventory / Settings → Locations | Sold-out badge, disabled Add to cart, store pickup availability |
| **Theme Editor** | Online Store → Themes → Customize | Banners, announcement bar, footer, homepage layout, header |

What is **not** controlled from the Shopify admin (needs a developer — see Part 15): the main navigation menu, the brand list in the menu, and the lens package list/prices shown in the lens wizard.

---

## 3. Golden rules

1. **Tags are exact.** Type them in lowercase with hyphens exactly as shown in Part 4 (`power-required`, not `Power Required` or `power_required`). Treat tags as case-sensitive and spelling-sensitive.
2. **One buying experience per product.** Contact lens → `power-*` tags. Frame needing a lens choice → `no-boxes`. Anything else → no functional tags.
3. **Vendor spelling must match exactly** (`Acuvue`, not `ACUVUE` or `Acuvue Oasys`) or the product disappears from that brand's page.
4. **Metafield values must match the filter/quiz values exactly** (`Full-Rimmed`, not `Full Rimmed`). See Part 11.
5. **Never delete, archive or re-price the lens-package products** (Part 9) without telling a developer.
6. **Always preview a new product on the live store** and run the 30-second test in Part 6/7 before announcing it.
7. **Never edit theme code in the Shopify code editor** unless you are the developer. Use the Theme Editor (Customize) instead.
8. **Inventory settings differ by product kind:** real stock items track quantity; lens-package products must *not* track inventory (Part 12.2).

---

## 4. Tags — the complete guide

### 4.1 Functional tags (they change how the product page works)

| Tag | Applies to | What it does |
|---|---|---|
| `power-required` | Contact lenses | Shows the **prescription box**. Customer *must* fill power before Add to cart. No "No Power" choice. Quantity box is hidden — quantity = total boxes chosen. |
| `power-optional` | Contact lenses (coloured/plano/cosmetic) | Same prescription box, plus a **"No Power"** option for customers who want zero-power lenses. |
| `only-spherical` | Contact lenses (add to a `power-*` tag) | Hides **CYL** and **Axis**. Customer picks only SPH + Boxes. Use for lenses that don't come in cylinder/axis. |
| `no-boxes` | **Eyeglass frames** | Switches off the contact-lens prescription box and opens the **3-step lens wizard** on *Add to cart*. The normal quantity box stays. |

**What wins when tags conflict**

- `power-required` + `power-optional` on the same product → `power-required` wins. (Don't do this; it's an error.)
- `no-boxes` **always wins**: if present, the lens wizard opens and the prescription box never appears, whatever other tags exist.
- `only-spherical` on its own (no `power-*` tag) does **nothing**.
- For frames, `no-boxes` is the only tag that matters. Adding `power-required`/`power-optional` next to it is harmless but has no effect, so keep frames simple: **just `no-boxes`**.

**Legacy fallbacks (still work, but don't rely on them for new products):**

| If the product has… | It behaves like… |
|---|---|
| Metafield `custom.requires_power` = true | `power-required` |
| A variant option literally named `Pack Size` | `power-optional` |

Tags override these. A product with a `Pack Size` option but no tags is treated as "power optional" — usually *not* what you want for a toric lens, so always tag explicitly.

### 4.2 Decision table — "What tags does this product need?"

| I'm adding… | Tags | Customer experience |
|---|---|---|
| Toric / astigmatism / multifocal contact lens | `power-required` | SPH + CYL + Axis + Boxes, per eye |
| Standard spherical contact lens (no astigmatism) | `power-required`, `only-spherical` | SPH + Boxes, per eye |
| Coloured / cosmetic contact lens, may be zero-power | `power-optional` | SPH (or "No Power") + CYL + Axis + Boxes |
| Coloured spherical, may be zero-power | `power-optional`, `only-spherical` | SPH (or "No Power") + Boxes |
| Eyeglass frame (customer chooses lenses) | `no-boxes` | 3-step lens wizard |
| Sunglasses sold plain (no prescription option) | *(none)* | Normal Add to cart |
| Sunglasses where you want prescription lenses offered | `no-boxes` | 3-step lens wizard |
| Reading glasses, solutions, cases, accessories | *(none)* | Normal Add to cart |

### 4.3 Display & routing tags (not functional, but the site reads them)

| Tag | Used for |
|---|---|
| `Contact Lens`, `Eyeglasses`, `Sunglasses` (exactly these capitalised, with this spacing) | Shows the small **"Kindly call ahead to confirm availability"** badge image under the Add to cart button. Only these three tags trigger it. Note it is `Contact Lens` (singular). |
| `daily-contact` | Product appears under **Contact Lenses → Daily Disposable** (`/collections/contact-lenses/daily-contact`) |
| `monthly` | **Contact Lenses → Monthly** (`/collections/contact-lenses/monthly`) |
| `yearly-contact` | **Contact Lenses → Yearly** (`/collections/contact-lenses/yearly-contact`) |
| `lens-solution` | **Contact Lenses → Lens Solution** (`/collections/accessories/lens-solution`) |

How the routing tags work: the menu links to *collection + tag*. A product shows there only if it is **both** in the collection (`contact-lenses`, or `accessories` for solution) **and** carries the tag. Tag a product `monthly` but forget the `contact-lenses` collection → it will not appear.

### 4.4 Tags that do NOT do anything (so don't waste time on them)

- Gender, shape, colour, rim type and material are **not** tags — they are metafields (Part 5, Part 11).
- Brand is **not** a tag — it is the **Vendor** field.
- Tags like `new`, `sale`, `bestseller` have no effect. "On sale" badges appear automatically when *Compare-at price* is higher than *Price*. Home-page "New Arrivals" and "Best Sellers" are **collections** (Part 14).

### 4.5 Tagging checklist (paste into your process)

- [ ] Contact lens? → has exactly one of `power-required` / `power-optional`
- [ ] No-astigmatism lens? → also `only-spherical`
- [ ] Wear schedule? → `daily-contact` / `monthly` / `yearly-contact`
- [ ] In the `contact-lenses` collection?
- [ ] Frame with lens wizard? → `no-boxes` (and nothing else functional)
- [ ] Capital-letter display tag if you want the call-ahead badge: `Contact Lens` / `Eyeglasses` / `Sunglasses`
- [ ] No typos, no extra spaces, no underscores

### 4.6 Bulk tagging

- **Select many products** in Products → tick boxes → **Add tags** (bulk action). Fastest for batches.
- **CSV import** (Products → Import): the `Tags` column is comma-separated, e.g. `power-required, only-spherical, daily-contact`.
- Before any bulk change, **export a backup CSV** (Products → Export → all products).
- To audit: Products → filter **Tagged with** `power-required` etc., or search `tag:power-required`. Check there is no contact lens missing a tag by filtering the `contact-lenses` collection and looking at the tags column.

---

## 5. Metafields — product data fields

Open any product and scroll to **Metafields** (or Settings → Custom data → Products to see/create definitions). All are in the **`custom`** namespace.

> **Units are added for you.** The website appends "mm", "g" or "%". Enter **just the number** (`38`, not `38%`; `8.6`, not `8.6 mm`).

### 5.1 Frame specifications (shown in the "Frame Specifications" box)

| Metafield | Enter | Shown as |
|---|---|---|
| `custom.lens_width` | `52` | Lens Width 52 mm |
| `custom.bridge_width` | `18` | Bridge Width 18 mm |
| `custom.temple_length` | `145` | Temple Length 145 mm |
| `custom.frame_width` | `140` | Frame Width 140 mm |
| `custom.lens_height` | `40` | Lens Height 40 mm |
| `custom.frame_weight` | `25` | Weight 25 g |
| `custom.frame_material` | `Acetate` | Material badge (also shown on the product card) |
| `custom.frame_shape` | `Rectangle` | Shape badge |
| `custom.lens_type_compatibility` | list: `Single Vision`, `Progressive` | "Lens Types" tags |

The measurement diagram only appears if at least one measurement is filled in. Empty fields are simply hidden.

### 5.2 Contact lens specifications (shown in the "Lens Specifications" box)

| Metafield | Enter | Shown as |
|---|---|---|
| `custom.base_curve` | `8.6` | Base Curve (BC) 8.6 mm |
| `custom.diameter` | `14.0` | Diameter 14.0 mm |
| `custom.water_content` | `38` | Water Content 38% |
| `custom.dk_value` | `100` | Dk/t (Oxygen) |
| `custom.lens_material` | `Silicone Hydrogel` | Material badge |
| `custom.replacement_schedule` | `Monthly` | Replacement badge |
| `custom.wear_type` | `Daily Wear` | Wear Type badge |
| `custom.uv_protection` | true/false | UV Protection Yes/No |
| `custom.available_pack_sizes` | list: `6 Lenses`, `30 Lenses` | Pack Sizes tags |

If any contact-lens spec is filled, the contact lens box is shown (with a "valid prescription required" note). If frame specs are filled, the frame box is shown.

### 5.3 Filter / quiz metafields (these drive filtering — Part 11)

| Metafield | Allowed values (must match exactly) | Used by |
|---|---|---|
| `custom.gender` | `Men`, `Women`, `Kids`, `Teens`, `Unisex` | Gender filter, Men's/Women's/Unisex sunglasses menu links, quiz |
| `custom.shape` | `Round`, `Oval`, `Square`, `Rectangle`, `Rectangular`, `Aviator`, `Cat-Eye`, `Wayfarer`, `Geometric` … | Shape pills under the filter bar, Aviator/Square/Rectangle menu links, quiz |
| `custom.color` | `Black`, `Brown`, `Grey`, `Tortoise`, `Gold`, `Silver`, `Blue`, … (see Part 11) | Colour filter, quiz |
| `custom.rim_type` | `Full-Rimmed`, `Semi-Rimmed`, `Rimless` | Rim filter, quiz |

> ⚠️ **Two different "shape" fields exist.** `custom.shape` (filters/quiz) and `custom.frame_shape` (the spec badge). Fill **both**; they are independent. The same goes for material (`frame_material` is the spec badge; there is no material filter by default).

### 5.4 Prescription range per product — `custom.power_values` (contact lenses)

Controls which powers a customer can pick for **this** lens. If empty, the default is SPH 0.00 to −9.00 in 0.25 steps; CYL −0.75/−1.25/−1.75; axis 10–180 in steps.

**Type must be JSON.** Paste one of these:

Range-based SPH (most common):
```json
{
  "sph": { "min": -6.00, "max": 0, "step": 0.25 },
  "cyl": ["-0.75", "-1.25", "-1.75"],
  "cylForZeroSph": ["-2.25"],
  "axis": ["10", "20", "60", "90", "180"]
}
```

Explicit SPH list (uneven ranges):
```json
{
  "sph": ["-0.50", "-1.00", "-1.50", "-3.00", "-6.00"],
  "cyl": ["-0.75", "-1.25", "-1.75", "-2.25"],
  "axis": ["10", "20", "90", "180"]
}
```

Plus powers (farsighted): `{ "sph": { "min": -6.00, "max": 4.00, "step": 0.25 } }`. Plus values show a `+` automatically.

| Field | Meaning | Default if omitted |
|---|---|---|
| `sph` | `{min,max,step}` or a list | min −9, max 0, step 0.25 |
| `cyl` | CYL options when SPH ≠ 0 | −0.75, −1.25, −1.75 |
| `cylForZeroSph` | CYL options when SPH is exactly 0.00 | −2.25 |
| `axis` | Axis degrees | 10, 20, 60, 70, 80, 90, 100, 110, 120, 160, 170, 180 |

You can omit any field; omitted fields use the default. For `only-spherical` products only `sph` matters.

**Safety:** if the JSON is invalid the site silently falls back to the default range — so *always preview* after pasting. Validate JSON at jsonlint.com first.

**Bulk edit:** Products → Bulk editor → add the `power_values` column, or CSV column `Metafield: custom.power_values [json]`.

---

## 6. How-to: add a contact lens

1. **Products → Add product.**
2. **Title**, **Description**, **Images**, **Price**, **SKU**, **Quantity** (see Part 12 for inventory).
3. **Vendor:** exact brand spelling from Part 10.3 (`Acuvue`, `CooperVision`, `Bausch+Lomb`, `Alcon`, `Celebration`, `PolyLite`…).
4. **Variants (optional):** for pack sizes add an option, e.g. `Pack Size` → `6 Lenses`, `30 Lenses`. Give each variant its own price/SKU/stock.
5. **Tags** — pick from Part 4.2, e.g. toric: `power-required`; spherical: `power-required`, `only-spherical`; plus wear schedule (`daily-contact`/`monthly`/`yearly-contact`) and (optionally) `Contact Lens` for the call-ahead badge.
6. **Collections:** add to **`contact-lenses`** (required for the menu sub-pages and the Contact Lenses page).
7. **Metafields:** `custom.power_values` (if range differs from default) and spec fields from 5.2.
8. **Status: Active**, published to **Online Store**. Save.
9. **30-second test (do this every time):**
   - Open the product on the live store (not just admin preview).
   - Prescription box appears; dropdowns show *only* the powers you configured.
   - Add to cart is **disabled** until you fill at least one eye completely.
   - Add to cart → cart drawer shows `Left Eye (OS) SPH`, `Boxes`, etc. Quantity = left boxes + right boxes.
   - It appears under its **Contact Lenses** sub-menu (Daily/Monthly/Yearly) and under its brand.

---

## 7. How-to: add an eyeglass frame

1. **Products → Add product.** Title, Description, Images (several angles; image order = gallery order), Price (**frame price only**; lenses are added separately by the wizard).
2. **Vendor:** the brand (e.g. `IDEE`, `IRUS`, `FILA`, `POLICE`).
3. **Variants:** use the option name **`Color`** (exactly) — the product card draws small colour dots from it. Colour names containing common words (`Black`, `Gold`, `Rose Gold`, `Tortoise`, `Havana`, `Gunmetal`, `Navy`…) get the right dot colour automatically; unusual names fall back to a neutral dot.
4. **Tags:** `no-boxes` (and optionally `Eyeglasses` for the call-ahead badge).
5. **Collections:** add to `eyeglasses`, plus the specific ones: `mens-eyeglasses` / `womens-eyeglasses` / `kids-eyeglasses` / `unisex`, and rim type: `full-rimmed-frames` / `semi-rimmed-frames` / `rimless-frames`. Optionally `new-arrivals` / `best-sellers`.
   *Tip: if these are smart (automated) collections driven by metafields or vendor, check the rules instead of adding by hand — see 10.1.*
6. **Metafields:** frame specs (5.1) **and** filter metafields (5.3): `gender`, `shape`, `color`, `rim_type`.
7. **Active** and published to Online Store. Save.
8. **30-second test:**
   - Product page opens normally; frame spec box shows measurements.
   - Click **Add to cart** → the lens wizard opens (Frame Only / Single Vision / Computer / Progressive / Bifocal).
   - Pick *Single Vision* → pick a lens package → enter prescription (or "Skip to upload prescription post checkout") → cart shows the frame **and** a separate lens line "For frame: <name>".
   - Remove the frame → the lens line disappears automatically.
   - The frame appears in the right collection, and in the filters for its gender/shape/colour.

---

## 8. How-to: add sunglasses, reading glasses, accessories

**Sunglasses**
- Add to the `sunglasses` collection. Fill the filter metafields (`gender`, `shape`, `color`) — the Men's/Unisex/Aviator/Square/Rectangle menu links are filter links, so a missing `gender` or `shape` hides the product there.
- Tags: none for plain sunglasses; `no-boxes` only if you want prescription lenses to be offered (the wizard). Optional `Sunglasses` display tag for the call-ahead badge.

**Reading glasses**
- Collection `reading-glasses`. No tags (plain Add to cart). If you ever need a power choice, use variants (e.g. option `Power` = +1.00, +1.50 …) with their own stock.

**Lens solution, cases, accessories**
- Collection `accessories`. No functional tags. For solution add `lens-solution` so it appears in **Contact Lenses → Lens Solution**.

---

## 9. Eyeglass lens packages (the lens wizard)

### 9.1 How it works (so you can support customers)

When a customer buys a frame with a lens package:

1. They choose a **Power Type**: *Frame Only*, *Single Vision*, *Computer*, *Progressive*, *Bifocal*.
2. They choose a **lens package** (and a **Low / High power** toggle: Low = SPH −6 to +6, CYL up to −4; High = SPH −16 to +9, CYL up to −6).
3. They enter a prescription **or** choose *Skip to upload prescription post checkout* (not required for *Computer* and *Frame Only*).
4. The **frame** and a **separate lens line item** go into the cart, linked by a hidden *Pair ID* and shown as "For frame: …". If the frame is removed, the orphan lens line is removed too.

The lens packages are **real Shopify products/variants** (so the lens gets billed and inventoried). The wizard has a built-in list that points to them by **variant ID**.

### 9.2 Current lens catalogue (as built)

| Power type | Low-power packages | High-power packages |
|---|---|---|
| Single Vision | Glare-Zero ₹1,200 · BlueGuard + ₹1,600 · BlueShield Ultra ₹2,500 · PureView ₹4,900 · ZEISS FSV ClassicPlus 1.6 ₹4,700 | Glare-Zero ₹2,400 · BlueGuard + ₹2,800 · PureView ₹6,100 · ZEISS FSV ClearView 1.6 PhotoFusion X ₹16,000 |
| Computer | BlueGuard + ₹1,600 | *none ("No Lens found")* |
| Progressive | Vantage Digital + Glare-Zero ₹5,500 … up to Vantage Flow + PureView ₹33,500 (8 packages) | Vantage Digital ₹5,500 … up to Vantage Flow + PureView ₹33,500 (8 packages) |
| Bifocal | Essential ₹1,500 · Glare-Zero ₹2,100 · BlueGuard + ₹3,100 · NightCruiser ₹4,100 · PureView ₹5,500 | *none* |

The authoritative list is in `snippets/lens-selector-modal.liquid` (`LensConfig` block near the bottom).

### 9.3 Rules for the lens-package products in Shopify

- They must stay **Active** and **available on the Online Store sales channel**. A *Draft* or unpublished product **cannot be added to the cart** — the customer would get the frame without the lens. (Older notes that said "set to Draft" are wrong for this build.)
- Keep them **out of every collection** and, in **Search & Discovery → Search → Hide from search results** (or via the product's search-engine listing), so customers can't find them as normal products.
- Set them to **not track inventory** (or "Continue selling") so a lens never shows as sold out.
- **Never delete, archive or change the variant IDs.** Changing a price is allowed but see 9.4.

### 9.4 Changing lens prices — IMPORTANT

The price a customer **sees** in the wizard comes from the code list (`price`, `priceDisplay`). The price the customer is **charged** comes from the Shopify variant. **They must match.**

| If you want to… | Do |
|---|---|
| Change a lens price | 1) Update the Shopify variant price. 2) **🛠 Developer:** update `price` and `priceDisplay` for that entry in `LensConfig`. If you change only one, the customer sees one price and pays another. |
| Add a new lens package | 1) Create a variant in Shopify (on the lens product). 2) Copy its numeric **variant ID** (the number after `/variants/` in the admin URL). 3) **🛠 Developer:** add a line to `LensConfig` under the right power type and Low/High list with name, description, features, price, `priceDisplay`, `variantId`. |
| Remove a lens package | 🛠 Developer removes its line in `LensConfig`. Then you may archive the variant. |
| Fix "No Lens found" for a type | Add packages for that type/power (see above). |

A package with an **empty `variantId`** adds *nothing* for the lens (only the frame) — it records the choice as a note only.

---

## 10. Collections, menus and brands

### 10.1 Collections that must exist (handles must be exactly these)

| Collection (handle) | Used by |
|---|---|
| `eyeglasses`, `mens-eyeglasses`, `womens-eyeglasses`, `kids-eyeglasses`, `unisex` | Eyeglasses menu, homepage buttons, quiz (`eyeglasses`) |
| `full-rimmed-frames`, `semi-rimmed-frames`, `rimless-frames` | Eyeglasses menu, mega-menu tile |
| `sunglasses` | Sunglasses menu (filter links), quiz (`sunglasses`) |
| `contact-lenses`, `accessories` | Contact Lenses menu and tag routes |
| `reading-glasses` | Reading Glasses menu |
| `new-arrivals`, `best-sellers` | Homepage rails |
| `featured-collection` | Cart page "Featured Collection" |
| `all` (automatic) | Brands page / brand links |

**Rename the title freely, but never change a collection's handle** (the URL slug) — menu links and the quiz hard-code them. A missing handle = a 404.

**Creating a collection:** Products → Collections → Create. *Manual* (hand-pick) or *Automated* (rules, e.g. "Vendor is IDEE", or "Tag is power-required"). Automated is safer for ongoing catalogs — new products join automatically.

### 10.2 The main menu is defined in code

The navigation (Home, Eyeglasses, Sunglasses, Contact Lenses, Reading Glasses, Brands, Ray-Ban Meta) is **not** the Shopify "Navigation" menu. It lives in `snippets/theme-menu.liquid`. Editing Online Store → Navigation → Main menu **does nothing** for the desktop/mobile menu.

- To change menu items: **🛠 Developer** edits `theme-menu.liquid` (one line per top item, format `Title|URL|Child>URL;Child>URL`; `[NEW]`/`[SALE]` in a child title shows a badge).
- Escape hatch: Theme Editor → Header → **Navigation source** → "Shopify menu" lets you use the normal Navigation menu instead.
- The **promo tiles** under each dropdown ARE no-code: Theme Editor → Header → *Mega menu image* blocks (the *Top menu name* must match the menu title exactly, e.g. `Eyeglasses`; a block without an image is skipped; max 2 tiles per dropdown).

### 10.3 Brands (Vendor) — exact spellings

The **Brands** menu lists these vendors: `IDEE`, `IRUS`, `FILA`, `POLICE`, `Acuvue`, `Bausch+Lomb`, `Celebration`, `PolyLite`, `CooperVision`, `Alcon`. Logo tiles: Ray-Ban, FILA, ACUVUE, CooperVision. The quiz also offers `IDEE-KIDS` and `IDEE-YOUNG`.

- A product appears on a brand page only if its **Vendor** matches exactly.
- **New brand?** Set the Vendor on products (it will show in the Vendor filter automatically), but to add it to the **Brands menu/tiles** a 🛠 developer must add it to `brand_vendors` / `brand_tiles` in `theme-menu.liquid` (and brand artwork in `assets/`).
- **Ray-Ban:** if a customer opens the Ray-Ban filter and the store has no Ray-Ban products, the site automatically redirects them to the **Ray-Ban Meta** showcase page (controlled by the *Feature flags → Ray-Ban Meta* theme setting).

---

## 11. Filters and the "Find Your Best Match" quiz

### 11.1 Filters (Shopify Search & Discovery app)

Shoppers filter on collection pages using Shopify's **Search & Discovery** app: Apps → Search & Discovery → **Filters**. The site expects these filters to exist:

- Vendor (Brand), Price, and the metafield filters **Gender** (`custom.gender`), **Shape** (`custom.shape`), **Color** (`custom.color`), **Rim type** (`custom.rim_type`).
- The **shape pills** under the filter bar are built from the *Shape* filter. If the Shape filter is removed/disabled in Search & Discovery, the pills disappear.
- For a metafield to be filterable it must exist as a **definition** (Settings → Custom data → Products) and be added as a filter in Search & Discovery.

### 11.2 The quiz (Online Store page: *Find your best match* → `page.product-quiz`)

The quiz asks: Eyeglasses/Sunglasses → Who for (Men/Women/Kids/Teens) → Usage → Face shape → Colour → Budget → Brand, then **sends the shopper to a pre-filtered collection** (`/collections/eyeglasses` or `/sunglasses` with filters, sorted best-selling). If no products match, it **automatically relaxes the filters** one at a time (brand → colour → rim → shape → price) until it finds products.

How answers map to your product data — **these exact values must exist in your metafields/vendors**:

| Question | Answer shown | Matches this `custom.*` value(s) |
|---|---|---|
| Who for | Men / Women | `gender` = Men (or Women) **plus Unisex** |
| | Kids / Teens | `gender` = Kids (or Teens). (Sunglasses also include Unisex) |
| Usage | Durable for everyday use | `rim_type` = Full-Rimmed |
| | Lightweight comfort | `rim_type` = Rimless or Semi-Rimmed |
| | Work or study (eyeglasses only) | `rim_type` = Full-Rimmed or Semi-Rimmed |
| | Style first | *(no filter)* |
| Face shape | Round face | `shape` = Rectangle, Rectangular, Square |
| | Square face | `shape` = Round, Oval |
| | Oval / Not sure | *(no filter)* |
| Colour | Classic neutrals | `color` = Black, Brown, Grey, Tortoise, Matte Black, Glossy Black, Shiny Black |
| | Warm and rich | Burgundy, Gold, Rose Gold, Havana, Dark Havana, Bronze |
| | Cool and modern | Blue, Silver, Gunmetal, Clear, Classic Gunmetal, Matte Silver |
| | Bold and colorful | Striped Green, Red / Bordeaux / Burgundy, Gold with Purple accents, Mystic, Olive / Khaki Green |
| Budget | Ranges | Price ₹999–2,500 · 2,500–5,000 · 5,000–8,000 · 8,000–14,000 |
| Brand | Brand | Vendor = IDEE / IDEE-KIDS / IDEE-YOUNG / FILA / IRUS / POLICE |

**Practical meaning:** a frame whose `color` is "Dark Brown" or `rim_type` is "Full Rimmed" will never be matched by the quiz. Use the exact values above (or ask a developer to extend the quiz when you introduce new colour names). Quiz questions and answers can also be reworded in the Theme Editor (page *Find your best match*); the *answer value* fields are the matching keys — don't change those without a developer.

---

## 12. Warehouse & inventory management

### 12.1 Set up locations (Shopify)

- **Settings → Locations.** Add each stock location (e.g. *Ashok Nagar Store*, *Warehouse*). Turn on **Fulfil online orders** for locations that can ship; turn on **Local pickup** for the store if you offer pickup — the product page then shows "pickup availability" automatically.
- Set the **default location** orders are routed from; use location priority if you have more than one.

### 12.2 Tracking stock per product

On each product variant → **Inventory**:

| Setting | Use for | Effect on the site |
|---|---|---|
| **Track quantity ON**, "Continue selling when out of stock" **OFF** | Normal stock items | At 0 stock the button turns **Sold out** and is disabled; card shows a *Sold out* badge |
| Track quantity ON, "Continue selling" **ON** | Made-to-order / backorder | Customers can still buy at 0 |
| Track quantity **OFF** | **Lens-package variants**, services | Never sells out |

**Always set a SKU and (if you use them) a barcode** for every variant. Pack sizes → one variant per pack with its own SKU/stock.

### 12.3 Adjusting stock

- **Products → Inventory:** edit *Available* per location inline; use **Import/Export** for bulk updates (CSV from the Inventory page).
- **Transfers** (Products → Transfers) to move stock between locations; **Purchase orders** if you receive from suppliers.
- Receive deliveries by updating Available, or via a transfer/PO so history is kept.
- Use **Inventory history** (click the quantity) to see why a number changed.

### 12.4 Contact lens inventory — the important catch

- Stock is **per variant**, not per power. A customer who orders Left −2.50 ×2 boxes and Right −3.00 ×1 box places **one line item of quantity 3** on that SKU. The **power is only a note on the line item** (Part 13).
- So Shopify tells you *how many boxes* but **not which powers** you still hold. If you stock by power, you must keep that in your own sheet/system, or create a **variant per power** for the most popular powers (not supported by the prescription box — talk to a developer first).
- A lens sells out at the **variant** level (e.g. the *30 Lenses* pack) and the product-level button greys out accordingly.

### 12.5 The "Kindly call ahead" badge

Products tagged `Contact Lens`, `Eyeglasses` or `Sunglasses` show a small badge asking customers to call **+91 97910 20440** to confirm availability. Change the badge image in Theme Editor → Product page → *Buy buttons* block → *Stock badge*. Remove the image to hide it on all products.

### 12.6 Daily/weekly stock routine (suggested)

1. Products → Inventory → filter **Low stock** / *Out of stock* — reorder or hide.
2. Reconcile physical counts to Available for fast movers weekly.
3. Check **Orders → Unfulfilled** — contact lens orders need power-picking (Part 13).
4. Never leave a product at "0 stock + continue selling" accidentally — review it monthly.

---

## 13. Processing orders: reading prescriptions

Prescription data travels as **line item properties** on the order (Orders → open order → under the product line).

### 13.1 Contact lens orders

| Property | Example |
|---|---|
| `Left Eye (OS) SPH` / `CYL` / `Axis` / `Boxes` | `-2.50` / `-1.25` / `180` / `2` |
| `Right Eye (OD) SPH` / `CYL` / `Axis` / `Boxes` | `-3.00` / `-0.75` / `90` / `1` |
| `no-power` as SPH | Customer chose "No Power" (plano) |
| `N/A` as CYL/Axis | No cylinder needed |

- **Order quantity = Left boxes + Right boxes.**
- `OS` = left eye, `OD` = right eye.
- For `only-spherical` products there are no CYL/Axis properties.

### 13.2 Eyeglass orders

Two lines per pair (frame + lens). Frame line properties:

| Property | Values |
|---|---|
| `Power Type` | Frame Only · Single Vision · Computer · Progressive · Bifocal |
| `Lens Package` | The package name, or `No Lens` |
| `Prescription` | `Manual` (power entered, see `Left/Right Eye (OS/OD) SPH/CYL/Axis` properties) · `Upload After Purchase` · `N/A` |
| `Pair ID` | Internal link between frame and lens lines |

Lens line properties: `Pair ID` and `For Frame` (frame name).

### 13.3 When the prescription is "Upload After Purchase"

The theme offers the choice but **does not include a file-upload feature** — nothing is wired to receive the file. You must **contact the customer** (WhatsApp/email/phone) to collect the prescription before making the lenses. Recommended: add this to your order-confirmation email template ("Reply with a photo of your prescription"). If you install a file-upload app, it needs a developer to connect it to the product page.

> Always **re-confirm the prescription** with the customer before cutting lenses.

---

## 14. Homepage & look-and-feel (no code)

Online Store → Themes → **Customize**. Safe to change:

| What | Where |
|---|---|
| Announcement bar text | Header group → Announcement bar |
| Logo/emblem, tagline | Header → *Logo style*, *Emblem image*, *Tagline* ("Estd. 1956 · Chennai") |
| Mega-menu promo tiles | Header → *Mega menu image* blocks |
| Cart drawer message ("Free Shipping on orders ₹7000+") | Header group → Cart drawer → Shipping message |
| Hero banners, category circles, "70 Years of Clear Vision" strip | Home page sections |
| **New Arrivals / Best Sellers rails** | Home → Featured collection → pick the collection. To feature a product, **add it to the `new-arrivals` / `best-sellers` collection** |
| Footer, store locations, social links | Footer group |
| Colours, fonts, button styles | Theme settings |
| Product page "Lens Care", "Shipping & Returns", "Frame Care" text | Product page → Collapsible rows |
| Hide shape pills | Collection page → Product grid → *Show shape quick filters* |
| Show/hide Ray-Ban Meta page and menu item | Theme settings → Feature flags → *Ray-Ban Meta* |
| Currency code ("INR") | Theme settings → Currency format (untick *Show currency codes*) |

Don't use the Shopify code editor. After editing, **Save**, then preview on mobile (toggle the phone icon) before leaving.

---

## 15. Things that need a developer

| Task | Where |
|---|---|
| Change menu structure, add/remove menu items | `snippets/theme-menu.liquid` |
| Add a new brand to the Brands menu/tiles | `snippets/theme-menu.liquid` (+ artwork in `assets/`) |
| Add/edit/remove lens packages, change displayed lens prices | `LensConfig` in `snippets/lens-selector-modal.liquid` |
| New prescription behaviour (e.g. new fields) | `snippets/power-selector.liquid`, `assets/power-selector.js` |
| Extend quiz matching values | `assets/quiz.js`, `templates/page.product-quiz.json` |
| Add a new product *type* with its own tag behaviour | `snippets/buy-buttons.liquid`, `sections/main-product.liquid` |
| Wire a prescription upload app | Lens modal + product page |

**Files to leave alone:** `assets/app.css` (pre-compiled), `config/settings_data.json`, `templates/*.json` and `sections/*-group.json` (these are rewritten by the Theme Editor).

**Code & deploy:** repo `github.com/ThirumalaiRajR53/TRO-optical-theme`. Redesign branch `theme_overhaul`; stable `main`. The live store is connected to GitHub — confirm in Online Store → Themes which theme/branch is live before any change. Tests: `node --test tests/*.test.js` and `shopify theme check`. Local preview: `docker compose up preview` → http://localhost:4000 (mock data only). Full technical history and known limits: see `REDESIGN-2026.md`.

---

## 16. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Contact lens shows normal Add to cart / no prescription box | Missing `power-required`/`power-optional` tag, or typo | Fix tag (Part 4) |
| Frame skips the lens wizard | Missing `no-boxes` | Add `no-boxes` |
| Prescription box shows wrong/default powers | `custom.power_values` empty or invalid JSON | Re-paste valid JSON |
| CYL/Axis showing on a spherical lens | Missing `only-spherical` | Add it |
| Add to cart stays disabled | Prescription incomplete (need SPH, CYL/Axis if shown, and Boxes for at least one eye) — or variant sold out | Complete the fields / check stock |
| Product missing from a menu sub-page (Daily/Monthly/Yearly/Solution) | Missing routing tag **or** not in the `contact-lenses`/`accessories` collection | Add both |
| Product missing from a brand page | Vendor spelling/spacing differs | Correct Vendor |
| Product missing from filters or quiz results | `gender`/`shape`/`color`/`rim_type` empty or non-standard value | Fix metafield values (Part 5.3/11) |
| Shape pills missing | Shape filter not active in Search & Discovery, or no products with shape values | Enable filter / fill `shape` |
| Water content shows "38%%" | Entered `38%` | Enter `38` |
| Menu link 404 | Collection handle changed or doesn't exist | Restore handle / create collection |
| Menu edit in Navigation has no effect | Menu is code-defined | Part 10.2 |
| Lens price at checkout ≠ price in wizard | Variant price changed without updating the code list | Part 9.4 |
| Lens line missing from cart | Lens variant ID missing, or the lens product is Draft/unpublished | Part 9.3 |
| "No Lens found" in wizard | No packages configured for that type/power | Part 9.4 |
| Colour dots all grey | Colour option name unusual or option not named `Color` | Rename option / use standard colour names |
| New Arrivals rail empty | `new-arrivals` collection empty | Add products |
| Settings (logo/emblem/currency) look unapplied | Theme editor settings didn't sync from GitHub | Re-apply in the editor (see `REDESIGN-2026.md` §8) |
| Customer can check out a contact lens without prescription | "Buy it now" button bypasses the selector | See 18.1 |

---

## 17. Cheat sheets

### Tag cheat sheet

```
Toric / astigmatism contact lens       power-required
Spherical contact lens                 power-required, only-spherical
Coloured/plano contact lens            power-optional
Coloured spherical contact lens        power-optional, only-spherical
Eyeglass frame (lens wizard)           no-boxes
Plain sunglasses / reading glasses     (no tags)
Lens solution                          lens-solution   (+ collection: accessories)
Contact lens wear schedule             daily-contact | monthly | yearly-contact
Call-ahead badge                       Contact Lens | Eyeglasses | Sunglasses
```

### "New product" quick checklist

```
[ ] Title, description, images, price, SKU, stock
[ ] Vendor spelled exactly
[ ] Tags per decision table
[ ] Collections (category + gender/rim for frames; contact-lenses for lenses)
[ ] Metafields: specs + gender/shape/color/rim_type (frames) or power_values (lenses)
[ ] Option named "Color" for frames
[ ] Active + Online Store channel
[ ] Live-store test (prescription box / lens wizard / plain cart)
```

### Where things live (admin paths)

| I want to… | Go to |
|---|---|
| Add/edit product | Products |
| Bulk edit tags/prices/metafields | Products → tick items → Edit / Bulk editor |
| Stock levels | Products → Inventory |
| Locations / pickup | Settings → Locations |
| Metafield definitions | Settings → Custom data → Products |
| Filters | Apps → Search & Discovery → Filters |
| Collections | Products → Collections |
| Edit homepage/banners/footer | Online Store → Themes → Customize |
| View prescriptions | Orders → open order → line item |

---

## 18. Known issues and decisions still open

### 18.1 "Buy it now" bypasses prescriptions (decide before launch)

The product page has Shopify's **dynamic checkout / "Buy it now"** button turned on. It is rendered by Shopify and **skips** the prescription box and the lens wizard — a customer could buy a contact lens or frame with no prescription or lens.
**No-code fix:** Theme Editor → Product page → *Buy buttons* block → untick **Show dynamic checkout buttons**. Recommended.

### 18.2 Other known items (full detail in `REDESIGN-2026.md` §8)

- Lens wizard shows the frame price from the first-loaded variant; it isn't refreshed if the customer changes variant afterwards.
- Changing the colour/variant resets the prescription box visuals — customer re-selects.
- The wizard's own prescription form offers SPH −9.00 to +6.00, while its High-power tooltip quotes −16 to +9; the tooltip is wider than the form.
- Free-shipping threshold is ₹7,000 in the cart drawer and product page; make sure any other banner/copy matches.
- A "Summer Essentials 2024" mega-menu block, and quiz copy mentioning "Readers / Blue Light", are leftover content to refresh.
- Toric and coloured contact lenses have no dedicated menu entry; to add one: tag products (e.g. `toric`, `colored`) and ask a developer to add the menu line.
- Women's sunglasses are not in the menu because no products currently have `gender = Women` for sunglasses; the link can be added once stock exists.
- No automated prescription-file upload (Part 13.3).

---

## 19. Handover checklist

**Access (owner/developer to confirm on handover day)**

- [ ] Client has **Owner/Staff** access to Shopify with permissions: Products, Inventory, Orders, Collections, Customers, Themes (view/customize).
- [ ] Client has access to the GitHub repo (read) or developer contact for code changes.
- [ ] Sales channels, payment gateway, shipping rates, taxes confirmed.
- [ ] Domain, email (`support@rajhanopticals.com`) and phone (+91 97910 20440) verified in the footer/contact page.

**Store state to verify in Shopify admin** *(I could not inspect the live admin, so please confirm these)*

- [ ] Metafield definitions exist for every `custom.*` field in Part 5 (Settings → Custom data).
- [ ] Search & Discovery filters are enabled: Vendor, Price, Gender, Shape, Color, Rim type.
- [ ] All collection handles in Part 10.1 exist.
- [ ] Lens-package products are Active, on Online Store, hidden from search/collections, **not tracking inventory**.
- [ ] Every contact lens has a `power-*` tag; every frame has `no-boxes`; routing tags present.
- [ ] Vendor names match Part 10.3.
- [ ] "Buy it now" decision made (18.1).
- [ ] Theme settings from `REDESIGN-2026.md` §8 re-applied if missing (emblem logo, tagline, cart shipping message, currency code off).
- [ ] Test orders placed: one contact lens (both eyes), one frame with lens wizard (with and without prescription), one plain accessory — each viewed in Orders.

**Training**

- [ ] Add a contact lens end-to-end (Part 6)
- [ ] Add a frame end-to-end (Part 7)
- [ ] Bulk-tag with CSV and with the bulk action (Part 4.6)
- [ ] Adjust inventory and transfer stock (Part 12)
- [ ] Read a prescription from an order (Part 13)
- [ ] Know what to send to the developer (Part 15)
