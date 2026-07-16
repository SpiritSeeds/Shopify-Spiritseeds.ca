# Audit 02 — Interaction & Flow Audit

**Site:** https://spiritseeds.ca
**Date:** 16 July 2026
**Scope taken:** The full customer-facing storefront, walked as a first-time visitor trying to browse and buy jewelry. (Shopify Admin / back-office is not accessible from here — see *Skipped — needs owner*.)
**Method:** Live HTML fetched and inspected for every navigable route. Every finding below is backed by verbatim markup or a live HTTP response — nothing is inferred from a summary.

---

## Executive Summary (plain language)

Short version: **the site works — nothing crashes — but a shopper who wants to give you money keeps hitting walls.** The menus promise things that aren't there, the front page sells a sticker instead of jewelry, and the moment someone thinks "okay, but what if it doesn't fit / arrives broken?" there is literally nothing on the site to answer them.

The single most useful thing I found: **almost every dead-end traces back to one root cause — the store was never finished after you renamed it.** Old domain links, a 2023 copyright, "Under Construction" pages still wired into the menu, empty collections. It's not ten problems. It's one unfinished migration showing up in ten places.

> **⚠️ Correction to this audit (added after the content audit, 16 Jul 2026).**
> An earlier version of this report claimed the **Repairs & Warranty page has no way to request a repair**. **That was wrong, and I'm correcting it rather than leaving it.** The page *does* contain a working link — `<a href="https://spiritseedsform.notion.site/ebbfc338ec2c46c6983947ead47c6499?pvs=105">"REPAIR REQUEST FORM"</a>` — which returns `200 OK`. My original check only looked for a *Shopify-native* form (`form_type=contact`, `<textarea>`, `mailto:`, `tel:`) on the page itself, so an external form was invisible to it. The finding is downgraded from "broken flow" to a minor "off-site dependency" (it hands the customer to a Notion page mid-warranty-claim). **The repair flow is not broken.** Everything else in this report stands as verified.

> **➕ Added after the content audit:** the **`/pages/about` page is completely empty** — it renders `<h1 class="majortitle">About</h1>` followed by an empty `<div class="rte"></div>` and nothing else. It is live and crawlable. It is not linked from the main nav (the nav's "About" points to `/pages/story`), so it's an orphan — but it's indexable and will be found. Recommend deleting it or redirecting it to `/pages/story`.

### 1. Your front page gives a shopper nowhere to go but a guess

**What's wrong:** The homepage links to 3 products — a hoodie, a replacement chain, and a $5 sticker. To see any of your 147 pieces of jewelry, a visitor must pick one of 14 collection links from a menu and hope.

**Why it costs sales:** Browsing is the whole job of a jewelry homepage. Right now the only way in is to guess, and two of the menu options they might guess are **completely empty**. People don't work that hard for a brand they just met — they leave.

**How big a deal:** 🔴 **Critical.** This is the front door and it opens onto a hallway of unmarked doors.

### 2. Two menu items lead to totally blank pages

**What's wrong:** "Accessories" (main menu) and "Feather Earrings" (Earrings submenu) both open collections containing **zero products** — and the page doesn't even say "nothing here yet." You get a heading and white space.

**Why it costs sales:** A blank page is worse than no link. The visitor doesn't think "that category is empty," they think "this site is broken" — and that doubt now colours everything else, including whether their credit card is safe.

**How big a deal:** 🔴 **Critical.** Cheapest fix on this entire list. Hide the two links, done.

### 3. Your "Tear Drop" earrings menu shows hoodies and gift cards

**What's wrong:** Under Earrings, "Tear Drop" opens a collection of **52 products** containing pendants, chains, a hoodie, and gift cards. Meanwhile your actual Earrings collection has only **4** products.

**Why it costs sales:** Someone specifically shopping for tear-drop earrings — a person who knows what they want and is close to buying — gets served a hoodie. That's the exact moment you lose your best-qualified visitor.

**How big a deal:** 🟠 **High.** The collection rules are misconfigured, not the theme.

### 4. Your footer's "Gift Cards" link goes to an "Under Construction" page — but you sell gift cards

**What's wrong:** Footer "Gift Cards" points at `spiritseedpinecones.com/pages/under-construction` (your **old** domain, which then redirects here) and lands on a page saying "We're building something exciting!" Meanwhile a real $50 gift card product sits live at `/products/spirit-seed-gift-card`. Footer "Custom Orders" does the same thing — even though a finished `/pages/custom-orders` page exists and is in your top menu.

**Why it costs sales:** Gift cards are free money — no inventory, no shipping, instant revenue. You built the product and then routed people away from it. And "Under Construction" on a live store tells a shopper "come back later," which they never do.

**How big a deal:** 🟠 **High.** You already own everything needed; it's just wired wrong.

### 5. ~~There is no way to answer "what if I don't like it?"~~ → **CORRECTED: there is — but not where anyone will look**

> **⚠️ This finding was WRONG and is corrected (see audit 04, Correction 1).** You **do** have policies: `/pages/shipping-and-returns` (1,012 words, **14-day returns and exchanges**, full shipping rates, RMA process, contact email), `/pages/terms-and-conditions` (3,019 words), `/pages/privacy-policy` (1,159 words) — all linked from the footer. I checked Shopify's *native* `/policies/*` URLs, found 404s, and drew the wrong conclusion.

**What's actually wrong:** Those policies appear **only in the footer**. They're absent from the product page and the cart — the two places the question actually gets asked. And Shopify's **checkout** auto-links `/policies/*`, which are empty, so **checkout displays no policies at all**. On top of that, express checkout ("Buy it now" / Shop Pay / Apple Pay) is not enabled, so the final step is slower than it needs to be.

**Why it costs sales:** You wrote a real return policy and then put it in the one place nobody looks mid-decision.

**How big a deal:** 🟠 **High** (downgraded from Critical). A *surfacing* fix, not a *writing* fix.

---

## Findings — outward-facing (customers hit these)

| Screen | Type | Finding | Proof |
|---|---|---|---|
| Homepage | **Broken flow** | Only 3 product links exist, none of them jewelry: a hoodie, a chain, a sticker. 147 jewelry products unreachable in one click. | Live HTML: only `/products/bamboo-hoodie-spirit-squirrel`, `/products/custom-made-gold-chain`, `/products/spirit-seeds-sticker-special` |
| Main nav → Accessories | **Dead-end / broken flow** | `/collections/accessories` returns **0 products** and renders **no empty-state message** — just `<h1>Accessories</h1>` and blank space. | `GET /collections/accessories/products.json` → `{"products":[]}`; `/collections/accessories` HTML contains no "no products" string |
| Earrings nav → Feather Earrings | **Dead-end / broken flow** | `/collections/feather-pinecone-earrings` → **0 products**, no empty-state. | `GET .../feather-pinecone-earrings/products.json` → `{"products":[]}` |
| Earrings nav → Tear Drop | **Broken flow** | Labelled a tear-drop *earring* category; contains 52 products of types `["Pendant","Chain","Earring","Gift Cards","","Hoodie"]`. Earrings collection itself has only 4. | `GET .../tear-drop-pinecone-earrings/products.json` → 52 items; first titles: Amazonite, Amethyst, Arizona Turquoise, Beaded Paua Shell Mala Necklace… |
| Footer → Gift Cards | **Dead-end reference** | Links off-domain to `https://spiritseedpinecones.com/pages/under-construction` → "Under Construction". A real gift card product exists at `/products/spirit-seed-gift-card` ($50). | Footer: `Gift Cards -> https://spiritseedpinecones.com/pages/under-construction` |
| Footer → Custom Orders | **Dead-end + inconsistency** | Same under-construction target, while header "Custom Work" correctly goes to `/pages/custom-orders` (a complete page, `<h1>Our Custom Offerings</h1>`). Same concept, two destinations, one broken. | Footer: `Custom Orders -> https://spiritseedpinecones.com/pages/under-construction`; Header: `Custom Work -> /pages/custom-orders` |
| Footer nav → Crystal Meanings | **Dead-end reference** | Points to `/pages/under-construction` — live in the menu. | `Crystal Meanings -> /pages/under-construction` |
| Nav → Accessories (2 places) | **Inconsistency** | Header "Accessories" → `/collections/accessories` (**empty**). Footer "Accessories" → `/products/custom-made-gold-chain` (**a single product**). Same label, two destinations, one broken. | `Accessories -> /collections/accessories` and `Accessories -> /products/custom-made-gold-chain` |
| Nav → Crystal Pinecone(s) | **Inconsistency** | Header "Crystal Pinecone" → `/collections/crystal-pinecones-1` (39 products). Footer "Crystal Pinecones" → `/collections/pinecone-pendants` (44 products). Near-identical label, different destinations, different contents. | Both links present in live HTML |
| Nav → Mini / Opal Pinecone | **Inconsistency** | "Mini Pinecone" and "Opal Pinecone" both resolve to `/collections/exclusive-line`. Two promises, one page — a shopper hunting minis lands on opals. | `Mini Pinecone -> /collections/exclusive-line`; `Opal Pinecone -> /collections/exclusive-line` |
| Product page (PDP) | **Missing affordance** | **No express checkout.** No `shopify-payment-button`, no `data-shopify="payment-button"`. No Shop Pay / Apple Pay / G Pay / PayPal. Only a plain "Add to Cart". | PDP HTML: `<button class="button button--large button--full-width" type="submit" data-add-to-cart-text="Add to Cart">Add to Cart</button>` — and no payment-button element anywhere |
| Product page | **Missing affordance** | **No shipping or returns information** at the decision point. No delivery estimate, no processing time, no return window. | PDP: no match for `ships? (in\|within)\|delivery\|processing time` |
| Product page | **Dead-end reference** | `BreadcrumbList` schema is emitted, but **no breadcrumb UI is rendered** — the machine-readable back-path exists, the human one doesn't. | JSON-LD contains `"@type":"BreadcrumbList"`; no `<nav>` with breadcrumb class exists in the HTML |
| Product page | **Missing affordance** | Every product has exactly **1 variant** and is in stock — genuinely one-of-a-kind — but nothing says "only one available." | `products.json`: all 150 products have `variants.length === 1` |
| Repairs & Warranty page | **Off-site dependency** (downgraded — see correction) | The repair flow **works**, but it hands off to an external **Notion** form on a third-party domain (`spiritseedsform.notion.site`), whose browser tab title is just "Notion". Functional, but it drops the customer out of your brand at a trust-sensitive moment. | `<a href="https://spiritseedsform.notion.site/ebbfc338ec2c46c6983947ead47c6499?pvs=105" title="...">"REPAIR REQUEST FORM"</a>` — verified `200 OK` |
| ~~Sitewide~~ | ~~Missing affordance~~ | **❌ RETRACTED — this finding was wrong.** Policies **do** exist as custom pages and **are** footer-linked. See audit 04, Correction 1. My footer keyword scan only covered the first 9,000 characters after the footer marker and missed the links. | `/pages/shipping-and-returns` (1,012 w), `/pages/terms-and-conditions` (3,019 w), `/pages/privacy-policy` (1,159 w) — all 200 |
| Checkout | **Missing affordance** (replaces the above) | Shopify's checkout auto-links `/policies/*` — all four are **empty/404**, so **checkout shows no policy links**. Your real policies live at custom `/pages/*` URLs checkout doesn't know about. | 4× `GET /policies/*` → 404 |
| Product page / Cart | **Missing affordance** (replaces the above) | Returns and shipping appear **only** in the footer — never at the decision point. You have a 14-day return window and a lifetime warranty and neither is shown on the product page. | PDP scan: no shipping/returns text |
| ~~Sitewide~~ | ~~Missing affordance~~ | **❌ RETRACTED — wrong.** An email **is** published: `spiritseedspinecones@gmail.com`, in the returns policy. Real (smaller) issue: it's a Gmail address using the **retired** brand name, and it's buried in a policy page rather than on `/pages/contact`. | `/pages/shipping-and-returns` |
| Cart | **Missing affordance** | No returns/guarantee reassurance and no shipping estimate at the point of commitment. | `/cart` — generic theme boilerplate only |
| Empty collections | **Broken flow** | Neither empty collection renders an empty state or a "browse everything instead" CTA. Page just ends. | `/collections/accessories` HTML: no `no products\|there are no products\|empty collection` match |

### Copy defects encountered while walking (flow-adjacent)

| Location | Issue |
|---|---|
| Sitewide announcement bar | **"Reconnect with natures Harmoney"** → should be "Nature's Harmony". Two errors, on every page. |
| Homepage `<title>` | **"Living Pinecone Jewerly"** → "Jewelry" misspelled. |
| Footer nav | **"Earings"** → "Earrings". |
| Header nav | **"Made it Order"** → "Made to Order" (and it points to `/collections/previous-designs` — "previous designs" is not the same promise as "made to order"). |
| Footer | **"Copyright Spirit Seeds Pinecones 2023"** — three years stale, and uses the retired brand name. |
| Footer About | "Spirit Seeds **Pinecones** is Okanagan, British Columbia based" — retired brand name (but a genuinely good local-trust signal otherwise). |

### Pages missing an `<h1>` (navigation/structure)

`/pages/story`, `/pages/contact`, `/pages/the-handmade-process`, `/pages/pinecone-symbolism` — all render with **no `<h1>` at all**. A visitor landing from search gets no page-level heading telling them where they are.

---

## Findings — internal (admin / back-office)

**Not audited.** Shopify Admin is behind authentication and outside this audit's reach. See *Skipped — needs owner*.

However, three findings above are **almost certainly Admin-side configuration, not theme code** — the fixing session should be told this so they don't go hunting in Liquid:

- Empty `accessories` and `feather-pinecone-earrings` collections → Admin → Products → Collections
- `tear-drop-pinecone-earrings` containing hoodies and gift cards → that collection's automated rules are wrong
- Missing policy pages → Admin → Settings → Policies (Shopify auto-generates templates)
- Footer links to the old domain → Admin → Content → Menus
- Missing express checkout → Admin → Settings → Payments (dynamic checkout buttons)

---

## Root causes (the through-lines)

### 🔑 Root cause 1: The rebrand was never finished — the old store is still showing through

This one cause explains the majority of the dead-ends:

- Footer links point at **`spiritseedpinecones.com`** (the old domain)
- Footer copyright reads **"Spirit Seeds Pinecones 2023"**
- Product schema brand name is **"SpiritSeed Pinecones"** while the site says "Spirit Seeds"
- `<title>` says **"Pinecone Jewelry"** while `<h1>` says **"Forest Jewelry"**
- **`/pages/under-construction`** is still wired into two menus

**One fix closes the cluster:** do a single deliberate pass over Admin → Content → Menus and the footer section, retiring every old-domain URL, every under-construction target, and the old brand name. This is an afternoon of work that removes six separate customer-facing defects.

### 🔑 Root cause 2: Collections are the *only* way to browse — and the collection layer is unreliable

Because the homepage surfaces no jewelry, **100% of browsing depends on the collections menu.** That menu currently contains two empty collections, one collection full of the wrong product type, and three pairs of links whose labels collide or duplicate. The single load-bearing navigation path in the store is also its least reliable component.

**One fix closes the cluster:** put a featured-product grid on the homepage. It gives every visitor a path that doesn't depend on the collection layer being correct — and it's the same fix the SXO audit ranks #1.

### 🔑 Root cause 3 (REVISED): The trust layer exists — it's just never shown where the doubt happens

> **Revised after audit 04.** The original version of this said "there is no trust layer at all." **That was wrong.** You have a 14-day return policy, a full shipping rate table, a lifetime warranty, a working repair form, a privacy policy, and terms — all written, all live.

The real pattern: **every one of those lives in the footer or on its own page, and nowhere else.** The product page says nothing about returns, shipping, or the warranty. The cart says nothing. Checkout links nothing (Shopify's native `/policies/*` are empty). So a shopper mid-decision has to *go looking* for reassurance — and shoppers don't go looking, they leave.

**One fix closes the cluster:** surface the trust facts you already have at the point of decision — a short block on every product page reading *"14-day returns · Lifetime warranty · Ships from BC in 2 business days"* — and paste the policy text into Shopify Settings → Policies so checkout links it. **Zero new writing required.**

---

## Already done well (preserve these)

Real strengths — the fixing session should not break them:

- **The story pages are genuinely good and genuinely deep.** `/pages/the-handmade-process` (~1,900 words), `/pages/pinecone-symbolism` (~2,300 words), `/pages/makers` (`<h1>The Artisans</h1>`), `/pages/story`. This is exactly the E-E-A-T material most Shopify stores lack entirely. It's your biggest untapped asset.
- **Every page's nav links to those story pages** — the *wiring* is right, the pages just aren't connected from products contextually.
- **Product photography is excellent and complete.** 150/150 products have images; median ~6 per product. No product is missing a photo.
- **Contact and Custom Orders forms work properly** — `form_type=contact`, real email input, textarea, submit. The custom-orders page (`<h1>Our Custom Offerings</h1>`) is a well-built page.
- **Product schema exists and is well-formed** — `Product` + `BreadcrumbList` with correct SKU, price, currency, availability. Better than **all three** SERP competitors, none of whom emit Product schema.
- **404 page has proper recovery** — full nav plus a "Start shopping" CTA to `/collections/all`.
- **Add-to-cart works** — clean, standard, unbroken `<form action="/cart/add">`.
- **Search works.** "labradorite" returns results; gibberish correctly returns none.
- **Okanagan, BC** is named in the footer — a real, specific, local trust signal worth amplifying, not hiding.

---

## Suggested order of attack

**Audit only — nothing changed. This is for the session that does the fixes.**

### Tier 1 — customer-facing core-flow breakers (do these first)
1. **Put a featured-jewelry grid on the homepage** — 12–24 pendants. *Closes root cause 2. Now #1 — confirmed post-JS in audit 04.*
2. **Surface your policies where they matter** (revised): paste your existing policy text into Admin → Settings → Policies so **checkout** links them, and add returns/shipping/warranty to the **product page**. You already wrote all of this — it just needs to be visible.
3. **Hide or fill the two empty collections** (`accessories`, `feather-pinecone-earrings`). *~2 min.*
4. **Repoint footer "Gift Cards"** → `/products/spirit-seed-gift-card`, **and footer "Custom Orders"** → `/pages/custom-orders`. *Free revenue path, currently severed.*
5. **Remove "Crystal Meanings" → `/pages/under-construction`** from the footer menu (or build the page).
6. **Enable express checkout** (Admin → Settings → Payments → dynamic checkout buttons).

### Tier 2 — root-cause fixes that unlock clusters
7. **One pass over all menus**: kill old-domain URLs, retire "Spirit Seeds Pinecones", fix "Earings" and "Made it Order". *Closes root cause 1.*
8. **Fix the `tear-drop-pinecone-earrings` collection rules** — it currently contains hoodies and gift cards.
9. **Resolve the label collisions**: "Accessories" ×2, "Crystal Pinecone(s)" ×2, "Mini/Opal Pinecone" → same page.
10. **Add shipping + returns info to the product page** — the decision moment.
11. *(Optional)* **Bring the repair request form on-site.** It currently works but lives on an external Notion page — a native Shopify form would keep the customer in your brand.

### Tier 3 — polish
12. Fix the two typos: `<title>` "Jewerly", announcement bar "natures Harmoney".
13. Update footer copyright 2023 → 2026.
14. Add `<h1>` to `/pages/story`, `/pages/contact`, `/pages/the-handmade-process`, `/pages/pinecone-symbolism`.
15. Render breadcrumbs on PDPs (schema already claims them).
16. Add "Only one available — one of a kind" to PDPs. Every product has exactly 1 variant; this is true, free, and on-brand.
17. Publish an email address and/or phone number.

---

## Skipped — needs owner

1. **Shopify Admin** — cannot verify collection rules, menu configuration, draft products, or payment settings from outside. Several fixes above live there, not in theme code.
2. **Checkout completion** — cannot place a test order without payment credentials. **With zero sales, this must be ruled out manually.** Please run one real test order end-to-end and confirm money arrives. This audit can prove the *Add to Cart* button works; it cannot prove checkout completes.
3. **JS-rendered content** — analysis used server-rendered HTML. The "you may also like" section and any review widget may load client-side and would not be visible here. A browser-based pass (Playwright) would confirm; not available in this run.
4. **Mobile interaction** — this audit inspected markup, not a real mobile viewport. Touch targets, drawer nav, and sticky add-to-cart need a device check. → Audit 04 covers mobile markup signals.
5. **Analytics** — no GA4/GSC access, so I cannot say *where* people actually drop. Findings are ranked by reasoning, not measured funnel data.

---

## Cross-references

| Finding | Handed to |
|---|---|
| Duplicate/junk product copy behind the "Tear Drop" collection | Audit 03 — content |
| Missing policies, warranty page with no action, thin trust layer | Audit 03 — content (E-E-A-T) |
| Missing breadcrumb UI, no express checkout, `<h1>` gaps, old-domain links | Audit 04 — technical |
| Homepage merchandising | Audit 01 — SXO (ranked #1 there too) |
