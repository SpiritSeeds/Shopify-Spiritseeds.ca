# Audit 03 — Content Quality & E-E-A-T

**Site:** https://spiritseeds.ca
**Date:** 16 July 2026
**Scope:** Product write-ups, brand story, trust signals (E-E-A-T), thin content, AI citation readiness
**Method:** Live fetch of all content pages and all 150 product descriptions via `products.json`. Boilerplate (nav, footer, and the ~200-country currency dropdown) stripped before word counts — this matters, see finding #1.

---

## Executive Summary (plain language)

Short version: **you wrote something genuinely special, and then put it on the pages nobody visits. The pages that have to sell — your 150 product pages — are filled with text copied out of a crystal encyclopedia that hundreds of other shops also copied.**

That's the whole content story in one sentence. Your story pages (the climb, the harvest, the artisan) are original, specific, and exactly what Google's quality guidelines reward. Your product pages are generic crystal lore that says nothing about the thing you're selling.

> **⚠️ Two findings in this report were later corrected by audit 04. Please read audit 04's "Corrections" section.** In short: **(1)** your policy pages **do** exist and are good (I checked the wrong URLs) — Trustworthiness revised 6/25 → 13/25, and the "publish policies" recommendation becomes "surface the policies you already have"; **(2)** a review app (**Fera.ai**) **is** installed — but it renders only placeholder stars, which is a worse problem than none. Corrections are marked inline below.

### 1. Your product descriptions are copied from a book — and so is everyone else's

**What's wrong:** Your product copy is lifted, near-verbatim, from **Judy Hall's *The Crystal Bible*** — a copyrighted book whose text is reproduced across dozens of crystal retail sites. Your Ethiopian Opal page reads: *"Opal is absorbent and reflective. It picks up thoughts and feelings, amplifies them, and returns them to source."* I searched that phrase — it appears on Crystal Vaults, Kernowcraft, Tiny Rituals, Raven Crystals, and many more.

**Why it costs sales:** Three separate problems in one. **(a)** Google has seen this text on a hundred domains already; it adds exactly zero ranking value. **(b)** It never mentions your product — no size, no metal, no chain, no pinecone, no craft. It describes a *stone*, not a *thing you made*. **(c)** It's copyrighted text you don't have a licence for.

**How big a deal:** 🔴 **Critical.** These are your 150 money pages, and the copy on them is doing nothing for you.

### 2. Your best writing is hidden on pages nobody has a reason to visit

**What's wrong:** `/pages/pinecone-symbolism` (908 words), `/pages/the-handmade-process` (576 words), `/pages/story` (424 words), `/pages/makers` (260 words) — this material is *original, first-hand and specific*: climbing pine trees in British Columbia, the pineal gland connection, "My name is Tristan… I have been making these for the last 7 years." **Not one product page links to any of it.**

**Why it costs sales:** This is precisely the "why should I trust you and pay $150" material — and it's three clicks away from the buy button. Meanwhile the competitor beating you in Google ranks partly on one specific word: **"Knobcone"** (their pinecone species). You have far better material and it's not where the decision happens.

**How big a deal:** 🔴 **Critical** — but it's the *happiest* finding in this whole suite. You don't need to write anything new. You need to move what you already wrote.

### 3. Your reviews aren't reviews — they're a review app's *loading placeholders*

> **⚠️ Partially corrected (see audit 04, Correction 2).** I originally wrote "there is no review app installed." **Wrong — Fera.ai is installed** and loads on every page. The corrected finding is worse, not better.

**What's wrong:** Fera.ai loads on every page (`cdn.fera.ai`, `api.fera.ai`), and on the homepage it renders **77 elements whose CSS classes literally contain the word `placeholder`** — `fera-storeRating-widget-placeholder`, `fera-placeholder fera-stars`. The ★★★★★ a visitor sees **are the app's skeleton loading state, not real ratings.** On product pages Fera renders **nothing at all**: no reviews, no rating, no "write a review" button. Alongside that, your homepage testimonial quotes have **no name, no date, no verification, and no review schema**.

**Why it costs sales:** A shopper sees five-star ratings with nothing behind them. Best case that reads as broken; worst case as dishonest — which is corrosive for a brand whose entire pitch is authenticity. You're also paying the page-weight cost of a review platform that displays zero reviews.

**How big a deal:** 🟠 **High.** With zero sales you have no reviews yet — honest and fine. But displaying *placeholder* stars is worse than displaying nothing. Either configure Fera or remove it.

### 4. Almost every image on your site is invisible to Google

**What's wrong:** Your homepage has 63 images; **62 have empty alt text** (`alt=""`). Your product pages: 58 of 59 images, empty. Only your logo has alt text — and it's `"Spirit Seeds "` with a stray trailing space.

**Why it costs sales:** Jewelry is *bought with the eyes*, and Google Images is a major shopping channel for it. Your photography is the strongest asset you have — 150/150 products photographed, ~6 shots each — and Google currently cannot tell what a single one of them shows. It's also inaccessible to anyone using a screen reader.

**How big a deal:** 🟠 **High.** An entire free traffic channel is switched off.

### 5. Your homepage has less real content than Google expects, and typos throughout

**What's wrong:** Your homepage looks like 1,846 words, but strip out the currency dropdown (which prints ~200 country names on every page) and **only 490 words of real content remain** — below the 500-word floor for a homepage. On top of that, "Jewerly" appears in your **homepage body copy**, not just the title tag. Your artisan page says "**Over 10 years** of Craftsmanship" in the heading and "the last **7 years**" in the body — two different numbers on one page.

**Why it costs sales:** The currency list is padding that dilutes every page. The typos undermine a premium price. And a heading that contradicts its own body text is exactly the kind of small tell that makes someone quietly close a tab.

**How big a deal:** 🟡 **Medium** individually, **High** cumulatively — they compound with everything else.

---

## Content Quality Score: **38 / 100**

| Component | Score | Notes |
|---|---|---|
| Originality | 4/20 | Product copy sourced from a widely-copied book; 81/150 products share descriptions with each other. |
| Topical coverage | 9/15 | Story pages cover the niche genuinely well; products cover nothing product-specific. |
| Readability | 7/15 | Flesch 38–52 on key pages (target 60–70). |
| Structure | 5/15 | Missing/duplicate H1s; heading hierarchy broken on several pages. |
| Multimedia | 7/15 | Excellent photography, ~zero alt text. |
| Internal linking | 3/10 | Story pages orphaned from products; no contextual cross-linking. |
| Freshness | 3/10 | 2023 copyright; "Winter Harvest" featured in July. |

---

## E-E-A-T Breakdown

| Factor | Score | Key Signals |
|---|---|---|
| **Experience** | **17**/25 | 🟢 **Your strongest area — by a distance.** Genuine first-hand narrative: *"My name is Tristan, the creator of Spirit Seeds. I have been making these little wonders for the last 7 years."* First-person account of climbing for cones, the pineal-gland origin story, real process documentation with original photography. This is the real thing and most competitors don't have it. 🔴 Deduction: none of it reaches a product page, and the experience claim contradicts itself (7 vs. 10 years). |
| **Expertise** | **8**/25 | 🟢 Tristan is named on `/pages/makers` with a years-of-craft claim. 🔴 No author bio, no `Person` schema, no photo of the maker, no credentials, no named byline on any product. 🔴 Product copy is *borrowed* expertise (a book), not demonstrated expertise. 🔴 No materials specification anywhere — for handmade jewelry, "what metal is this?" is a basic expertise signal and it's unanswered on all 150 products. |
| **Authoritativeness** | **5**/25 | 🔴 No press, no external citations, no "as seen in", no partnerships. 🔴 The warranty page says *"including repairs of Spirit Seeds purchased through our retailers"* — **you have retailers!** That's a real authority signal and it appears exactly once, in a subordinate clause on a warranty page. 🔴 Brand name is inconsistent across the site ("Spirit Seeds" / "Spirit Seeds Pinecones" / "SpiritSeed Pinecones" in schema). |
| **Trustworthiness** | **13**/25 *(revised up from 6)* | 🟢 **Policies exist and are strong** — 14-day returns, full shipping rate table, RMA process, 3,019-word terms, privacy policy. 🟢 Contact email published (`spiritseedspinecones@gmail.com`). 🟢 HTTPS valid. 🟢 Real location named. 🟢 Lifetime warranty + working repair form. 🔴 But policies are **footer-only** — absent from PDP, cart, and checkout (Shopify's native `/policies/*` are empty). 🔴 Reviews show **placeholder** stars with no reviews behind them. 🔴 Copyright says 2023. 🔴 Privacy policy cites a **dead domain** (`www.spirit-seeds.com`). 🔴 **Location contradiction**: footer says "Okanagan", shipping policy says "Vancouver studio". 🔴 Email is Gmail + retired brand name. 🔴 Unsourced claim: *"up to 100 active living tree seeds."* |

**Total E-E-A-T: 43/100** *(revised up from 36 — see audit 04, Correction 1)*

**The pattern:** you score well on the hardest thing to fake (real experience) and badly on the easiest things to fix (policies, contact details, attribution). That's an unusual and *very* fixable profile. Most stores have the opposite problem.

---

## AI Citation Readiness: **24 / 100**

How likely is your content to be quoted by ChatGPT, Perplexity, or Google AI Overviews?

| Signal | Score | Notes |
|---|---|---|
| Quotable facts | 3/20 | Almost no specifics. No species, no dimensions, no metals, no timelines. "Up to 100 active living tree seeds" is the one quotable stat and it's unsourced. |
| Structured data | 4/20 | Product + BreadcrumbList on PDPs (good). **Zero schema on the homepage.** No Organization, no Person, no FAQ, no Article. |
| Heading hierarchy | 3/15 | Duplicate H1 on homepage; **no H1 at all** on `/pages/story`, `/pages/contact`, `/pages/the-handmade-process`, `/pages/pinecone-symbolism`. |
| Answer-first format | 3/15 | Content is lyrical/narrative, not Q&A. No FAQ page (`/pages/faq` → 404). |
| Entity clarity | 3/15 | Brand name inconsistent across three variants. Maker named on one page only. |
| Freshness | 3/10 | No dates on any content. 2023 copyright. |
| First-party data | 5/5 | 🟢 The harvest/craft process **is** genuine first-party material — the raw ingredient is here, it's just not structured to be cited. |

**The opportunity:** "Pinecone symbolism" and "the pineal gland connection" are questions people genuinely ask AI assistants. You have a 908-word page on exactly that. Restructured with clear question-headings and FAQ schema, it's a realistic AI-citation win — and it would pull in exactly the audience predisposed to buy this product.

---

## Issues Found

### 🔴 Critical

| # | Issue | Evidence |
|---|---|---|
| 1 | **Product descriptions copied from a copyrighted book.** Text traced to Judy Hall's *The Crystal Bible*, reproduced across dozens of crystal sites. Zero SEO value + copyright exposure. | `ethiopian-opal-mini-2`: *"Opal is absorbent and reflective. It picks up thoughts and feelings, amplifies them, and returns them to source."* — verbatim on crystalvaults.com, kernowcraft.com, tinyrituals.co, ravencrystals.com and others |
| 2 | **81 of 150 products share a description with at least one other product.** Only **97 distinct descriptions** across 150 products. | 7 products share the "natural pinecone" text; 7 share the labradorite text; 4 share the earring text |
| 3 | **28 duplicate product titles covering 76 products.** Ten products are titled just "Labradorite". | `products.json` title collision analysis |
| 4 | **Descriptions describe the stone, never the product.** No dimensions, no metal, no chain spec, no pinecone species, no weight — on any of 150 products. | Full-text scan of all `body_html` |
| ~~5~~ | **❌ RETRACTED — "No policy pages" was WRONG.** Policies exist as custom pages and are footer-linked: `/pages/shipping-and-returns` (1,012 w, **14-day returns**, shipping rates, RMA process), `/pages/terms-and-conditions` (3,019 w), `/pages/privacy-policy` (1,159 w). I checked only Shopify's *native* `/policies/*` URLs. **Replacement finding:** those native URLs are empty, so **checkout shows no policies**; and the policies never appear on the product page or in the cart. See audit 04, Correction 1. | `GET /pages/shipping-and-returns` → 200 |
| 6 | **`/pages/about` is completely empty** — renders `<h1>About</h1>` and an empty rich-text div. Live and crawlable. | `<h1 class="majortitle">About</h1> </div> <div class="rte"> </div>` |

### 🟠 High

| # | Issue | Evidence |
|---|---|---|
| 7 | **62/63 homepage images and 58/59 PDP images have empty alt text.** | Only non-empty alt sitewide: `alt="Spirit Seeds "` (logo, trailing space) |
| 8 | **Reviews are anonymous** — no names, dates, verification, or schema. No review app installed. | 25 ★ characters + unattributed quotes; no `judge.me\|loox\|yotpo\|stamped` match |
| 9 | **Story pages orphaned from products.** No product page links to the craft story, the artisan, or the symbolism page. | PDP contextual-link scan |
| 10 | **Homepage real content = 490 words**, under the 500 floor, once the currency dropdown is excluded. | Boilerplate-stripped count |
| 11 | **"Jewerly" typo in homepage body copy** (not just the `<title>`), and again on `/pages/the-handmade-process`. | Homepage: *"Creating living Forest jewerly that allows you to carry…"*; process page heading: *"Spirit Seeds Jewerly"* |
| 12 | **Self-contradiction on the artisan page**: heading *"Over 10 years of Craftsmanship"* vs. body *"making these little wonders for the last 7 years"*. | `/pages/makers` |

### 🟡 Medium

| # | Issue | Evidence |
|---|---|---|
| 13 | **Readability below target.** Flesch: homepage 44.7, pinecone-symbolism 38.1, handmade-process 44.1 (target 60–70). Avg sentence 21.3 words (target 15–20). | Computed |
| 14 | **Typos sitewide.** "natures Harmoney" (announcement bar, every page); "Skillfuly", "realxed", "positive affect" (→ effect) on `/pages/makers`; "How to I get a repair Started?"; "Earings", "Made it Order", "Symbology" in menus. | Typo sweep across 9 pages |
| 15 | **Unsourced factual claim**: *"Every living pinecone we use contains up to 100 active living tree seeds."* | Homepage |
| 16 | **No FAQ page** (`/pages/faq` → 404) — no answer-first content for AI or shoppers. | |
| 17 | **Stale/seasonal**: "The Winter Harvest" featured on the homepage in July; footer copyright 2023. | |
| 18 | **Retailers mentioned once, in passing** — a wasted authority signal. | `/pages/repairs-and-warranty`: *"including repairs of Spirit Seeds purchased through our retailers"* |
| 19 | **56 of 150 products have zero tags**; 7 have no product type — weakens filtering and internal linking. | `products.json` |

---

## Recommendations

Ordered by impact. **Audit only — nothing changed.**

### Do first (highest value per hour)

1. **Rewrite product descriptions to describe the product, not the stone.** For each piece, state: pinecone species + where gathered, the stone and its origin, the metal, the dimensions, chain included or not, and *one* line of crystal meaning in your own words. This kills the copyright exposure, the duplicate content, and the "what am I actually buying?" gap in a single pass. Start with your 20 highest-priced pieces ($200+) — that's where the copy is doing the least and mattering the most.

2. **Put your own story on your product pages.** A short block on every PDP: *"Wild-gathered in the Okanagan, British Columbia. Hand-crafted by Tristan, 7 years at the bench."* + a link to `/pages/the-handmade-process`. You've already written all of this. It just needs to be where the buying happens.

3. **Surface the policies you already have.** *(Revised — see audit 04, Correction 1.)* Paste your existing policy text into Shopify → Settings → Policies so **checkout** links it, and put "14-day returns · Lifetime warranty · Ships from BC in 2 business days" **on every product page**. No new writing needed — you wrote it all already; it's just invisible where it counts.

4. **Add alt text to product images.** Pattern: `"Handmade labradorite and pinecone pendant on sterling silver chain — Spirit Seeds"`. Turns your best asset into a traffic channel.

5. **Fix the typos** — "Jewerly" (title + body + process page), "natures Harmoney" (sitewide bar), "Skillfuly"/"realxed"/"affect" (makers), "Earings"/"Made it Order" (menus).

6. **Resolve the 7-vs-10 years contradiction.**

### Do next

7. **Fix or remove Fera.** *(Revised — the app is already installed.)* It currently shows placeholder stars on the homepage and nothing on product pages. Either configure it properly (and enable review collection on PDPs + `aggregateRating` schema) or uninstall it and reclaim the page weight. Replace the anonymous testimonials with real, named, dated reviews as they arrive — 3 real ones beat 5 anonymous.
8. **Differentiate the 10 "Labradorite" titles** — `Labradorite Spirit Seed — Small (#PN021)` etc. Every piece is unique; the titles should say so.
9. **Delete or redirect `/pages/about`** (empty) → `/pages/story`.
10. **Build a real FAQ page** answering: shipping times, returns, chain included?, is the pinecone real?, will it break?, how do I care for it? Add FAQ schema. Serves both shoppers and AI assistants.
11. **Add Organization + Person schema.** Homepage has zero schema. Give Tristan a `Person` entity — a named maker is your credibility.
12. **Promote the retailer relationship.** "Stocked at [X]" is third-party validation you're currently hiding.
13. **Source or soften the "100 tree seeds" claim.**

### Do eventually

14. Shorten sentences toward the 15–20 word target; the lyrical voice is an asset but it's currently costing comprehension (Flesch 38 on your best page).
15. Restructure `/pages/pinecone-symbolism` with question-headings + FAQ schema — your strongest AI-citation candidate.
16. Add `<h1>` to the four pages missing one.
17. Swap "The Winter Harvest" for seasonal content in July, or make it evergreen.
18. Tag the 56 untagged products.

---

## Already done well (preserve these)

- **`/pages/pinecone-symbolism`** — 908 words on the pineal gland and pinecone iconography. Genuinely original, genuinely interesting, and a real differentiator. **Do not touch the substance.**
- **`/pages/the-handmade-process`** — 576 words of real process documentation, from canopy climb to finished piece. This is textbook "Experience" under Google's guidelines.
- **`/pages/makers`** — a named human being with a first-person account. Best-scoring page for readability (Flesch 62.3) and the single strongest E-E-A-T asset on the site.
- **The photography** — 150/150 products shot, ~6 images each. Nothing missing.
- **The Okanagan, BC** location — specific, real, verifiable.
- **The lifetime warranty** — a genuinely strong commercial promise that competitors don't offer. It deserves to be on every product page instead of buried.
- **The voice.** The writing is distinctive and un-generic. Nothing here reads as AI-generated slop — which, under the Sept 2025 quality guidelines, is worth more than it used to be.

---

## Skipped — needs owner

1. **Copyright verification.** I matched your product text to *The Crystal Bible* by phrase search. I can't confirm licensing. **If you have permission to use this text, this finding is void — please check.** If not, it should be rewritten regardless of SEO, and this is worth taking seriously.
2. **DataForSEO / keyword volume** — no credentials. Content gap analysis vs. competitors is directional only.
3. **Google Search Console** — cannot see which content already earns impressions, or whether duplicate descriptions are causing indexation suppression. This would directly measure finding #2.
4. **Review history** — cannot see whether the anonymous testimonials came from real past customers (e.g. in-person or market sales). If they're real people, getting their names and permission converts a weakness into a strength immediately.
5. **Retailer names** — the warranty page implies wholesale relationships. Cannot verify from outside; if real, this is a significant unused authority signal.

---

## Cross-references

| Finding | Handed to |
|---|---|
| Missing schema, empty alt text, H1 structure, `/pages/about` empty | Audit 04 — technical |
| Duplicate descriptions / thin product copy | Audit 01 — SXO (drives the "comparison shopper" persona failure) |
| Missing policies | Audit 02 — flow (ranked #1 there) |
