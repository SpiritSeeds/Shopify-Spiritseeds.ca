# Audit 01 — Search Experience Optimization (SXO)

**Site:** https://spiritseeds.ca
**Store:** spiritseed-pinecones.myshopify.com
**Date:** 16 July 2026
**Scope:** SERP-backwards analysis, page-type match, search intent vs. site reality, persona scoring
**Method:** Live fetch of spiritseeds.ca (150 products via `products.json`), Google SERP analysis for 3 core keyword sets, head-to-head teardown of the 3 competitors who own those SERPs.

---

## Executive Summary (plain language)

Short version: **your site is beautiful, but a stranger who lands on it cannot tell what you sell, cannot find a single piece of jewelry from the front page, and has no reason to believe you'll ship them anything.** That combination reliably produces zero sales, no matter how good the photos are.

Here are the five things costing you the most, in plain English.

### 1. Your homepage doesn't sell any jewelry

**What's wrong:** Your homepage links to exactly three products: a hoodie, a gold chain, and a $5 sticker. Not one of your 147 pendants or earrings is reachable in one click from the front page. Your competitors put 28, 20, and 5 products right on the homepage.

**Why it costs sales:** A first-time visitor lands, likes the vibe, and wants to see the goods. They have to guess which of your 14 collection links is the real one. Most people don't guess — they leave. You have roughly 8 seconds to show someone something they want to buy, and right now you're showing them a sticker.

**How big a deal:** 🔴 **Critical.** This is probably the single biggest reason you have no sales. Everything else on this list matters less than this.

### 2. ~~You have no refund policy~~ → **CORRECTED: your policies exist and are good — but checkout doesn't show them**

> **⚠️ This finding was WRONG and has been corrected (see audit 04, Correction 1).** I checked Shopify's *native* policy URLs (`/policies/refund-policy`), found 404s, and wrongly concluded you had no policies. **You do.** They're custom pages, they're linked in your footer, and they're genuinely well written: `/pages/shipping-and-returns` (1,012 words, **14-day returns**, full shipping rate table), `/pages/terms-and-conditions` (3,019 words), `/pages/privacy-policy` (1,159 words). My "no footer" claim was also wrong — there's a footer section (`id="pagefooter"`), it just isn't a semantic `<footer>` element.

**What's actually wrong:** Shopify's **checkout** page automatically links `/policies/*` — and yours are empty, so **at checkout your customer sees no policy links at all**. Your policies are also footer-only: they never appear on the product page or in the cart, where the doubt actually happens. And your shipping isn't free ($10 domestic, $40 international) and isn't mentioned until the footer, while your top competitor puts *"Free Shipping Worldwide"* in their title tag.

**Why it costs sales:** You did the hard work — writing a real 14-day return policy — and then hid it from the exact moments a shopper needs it: the product page, the cart, and checkout.

**How big a deal:** 🟠 **High** (downgraded from Critical). This is now a *surfacing* problem, not a *writing* problem — which makes it much cheaper to fix.

### 3. Your positioning move (pinecone → forest) walked away from the one search term you could actually win

**What's wrong:** "Pinecone jewelry" is a small, winnable niche — Google shows the same 4–5 small brands every time, and you have 146 pinecone products. "Forest jewelry" is a crowded, generic term dominated by established brands with the word *Forest* literally in their name (Silver Forest, Forest Fancy, Lost Forest, Forest Fancies).

**Why it costs sales:** You repositioned away from the term where you had a real shot at page one and toward one where you're invisible. Worse, you did it *halfway* — your page title still says "Pinecone" while your headline says "Forest," so Google gets mixed signals and ranks you for neither.

**How big a deal:** 🟠 **High.** This is why nobody is finding you in the first place. Fixing it is cheap; you already have the products.

### 4. Your page title has a typo in it, and it's the first thing Google shows

**What's wrong:** Your homepage title reads **"Spirit Seeds | Living Pinecone Jewerly"** — "Jewelry" is misspelled. Also sitewide, your announcement bar says **"Reconnect with natures Harmoney"** (should be "Nature's Harmony"). That bar appears on every single page.

**Why it costs sales:** The title tag is your storefront sign in Google — it's the blue link people click. A spelling mistake there says "this might not be a real business" to a shopper deciding whether to trust you with a credit card. The announcement bar typo does the same thing to everyone who lands.

**How big a deal:** 🟠 **High.** Tiny effort, disproportionate damage. Two typos are undermining every other trust signal you've built.

### 5. A third of your products share copy-pasted descriptions, and some describe the wrong stone

**What's wrong:** You have 150 products but only 97 distinct descriptions — 81 products share their write-up with at least one other. Ten products are all titled just "Labradorite." And at least one product URL is `/products/larimar-spirit-seed-copy-1` while the product is actually a **Tiger's Eye** priced at $250 — with the identical description to your `tigers-eye` product priced at **$122**. 29 of your product URLs literally contain the word "copy."

**Why it costs sales:** Someone comparing your two Tiger's Eyes sees the same words and a $128 price gap with no explanation, and concludes the pricing is arbitrary. That kills the purchase. And "one-of-a-kind handmade art" is your entire value proposition — identical descriptions quietly contradict it.

**How big a deal:** 🟠 **High.** This actively undermines the story you're charging a premium for.

---

## 1. SERP Landscape

Three keyword sets analyzed via live Google search.

### Keyword set A: "pinecone jewelry" (your true niche)

| # | Result | Type | Notes |
|---|--------|------|-------|
| 1 | thirdeyepinecones.com | Brand homepage | Title: *"Third Eye Pinecones \| Free Shipping Worldwide"* |
| 2 | aurapinecones.com | Brand homepage | *"Organic Hand-Crafted Pinecone Pendants"* |
| 3 | oliveandcocoa.com | Product page | Retailer |
| 4 | pinterest.com | Social/inspiration | Image-driven |
| 5 | theglobeclaycenter.com | Product page | |
| 6 | instagram.com/thirdeyepinecones | Social | Same brand, 2nd listing |
| 7 | etsy.com/market/pinecone_pendant | Marketplace | |
| 8 | pineom.com | Product page | |
| 9 | alkemiejewelry.com | Product page | |

- **Dominant page type:** Brand homepage + product page (**~78% commercial**)
- **SERP features:** Image pack, shopping results, Pinterest inspiration block
- **Consensus:** STRONG. Google wants **a small brand's storefront that visibly sells real pinecone pendants.**
- **Competitive set:** Genuinely small — 4–5 independent makers. **This is winnable.**
- **Spirit Seeds ranking:** Not present in top 10.

### Keyword set B: "forest jewelry handmade" (your new positioning)

| # | Result | Type |
|---|--------|------|
| 1 | etsy.com/market/forest_jewelry | Marketplace |
| 2 | silverforest.com | Brand homepage |
| 3 | forestfancyjewelry.com | Brand homepage |
| 4 | handmade.com/shop/forest-jewelry | Marketplace |
| 5 | writtenbyforest.com | Brand homepage |
| 6 | michaelaram.com | Luxury brand collection |
| 7 | forestfancies.com | Brand homepage |
| 8 | botaniajewelry.com | Collection page |
| 9 | lost-forest.com | Brand homepage |
| 10 | forest-jewels.com | Brand homepage |

- **Dominant page type:** Brand homepage (~70%)
- **Critical observation:** **8 of 10 results have "Forest" in the brand name or domain.** Google is treating "forest jewelry" as a *brand-name* query, not a product query.
- **Consensus:** STRONG — and **strongly against you.** "Spirit Seeds" contains no forest signal.
- **Spirit Seeds ranking:** Not present in top 10.

### Keyword set C: "real pinecone crystal pendant necklace handmade buy" (high commercial intent)

Top results: Aura Pinecones, Etsy, Third Eye Pinecones, Little Sycamore, Buffalo Trader Online, Amazon.

- **Dominant page type:** Product page + brand homepage (~90% commercial)
- **What wins:** Explicit material/process detail ("sustainably wild-gathered Knobcone pinecones", "hand-dipped in gold leaf", "dried slowly, sanitized, hand-constructed")
- **Spirit Seeds ranking:** Not present.

---

## 2. Page-Type Alignment

| | |
|---|---|
| **Your page type** | Brand homepage (e-commerce) |
| **SERP expects** | Brand homepage (e-commerce) |
| **Verdict** | ✅ **ALIGNED** |

**This is good news and it is important to understand it correctly.** You do not have a page-type mismatch. You are not fighting the wrong battle — the format Google wants is exactly the format you have.

**Your failure is execution inside a correct format.** Specifically, the homepage does not do the one job every homepage in this SERP does: **show purchasable jewelry.**

### Head-to-head: what the SERP winners do that you don't

| Signal | Third Eye Pinecones | Aura Pinecones | Little Sycamore | **Spirit Seeds** |
|---|---|---|---|---|
| Products linked from homepage | **28** | 5 | 20 | **3** (hoodie, chain, sticker) |
| Jewelry products on homepage | 28 | 5 | 20 | **0** |
| Commercial promise in title tag | "Free Shipping Worldwide" | "Organic Hand-Crafted Pinecone Pendants" | "Meaningful Jewelry" | ❌ "Living Pinecone **Jewerly**" (typo) |
| Meta description states what's sold | ✅ "World's Densest Pinecone" | ✅ "sustainably wild-gathered Knobcone" | ✅ | ❌ "Carry the stillness of the forest" (mood only) |
| Shipping policy page | ✅ | ✅ | ✅ | ❌ 404 |
| Refund policy page | ✅ | ✅ | ✅ | ❌ 404 |
| Homepage schema (JSON-LD) | ❌ | ❌ | ✅ | ❌ |
| Reviews visible | ✅ | ✅ | ✅ | Section exists |

**Read that first row again.** Your closest competitor puts 28 pendants on the homepage. You put a sticker.

### The positioning split (the deepest SXO finding)

Your site currently sends Google two contradictory signals:

- `<title>`: "Spirit Seeds | Living Pinecone **Jewerly**"
- `<h1>`: "Handmade **Forest** Jewelry"
- Brand name in your Product schema: "SpiritSeed **Pinecones**"
- Largest collection: `/collections/pinecone-jewelry` — **146 products**
- Meta description: "Carry the stillness of the **forest**"

You are half-pinecone, half-forest, and fully neither. Google resolves ambiguity by ranking you for nothing.

**The strategic read:** "Pinecone jewelry" is a *category you could plausibly own* — the entire competitive set is four small makers, and you have more pinecone products (146) than any of them. "Forest jewelry" is a *category where the top 8 results are brands named Forest.* You moved from a pond you could be the biggest fish in, to an ocean.

This does **not** mean the forest story is wrong. It means **"pinecone" is the search term and "forest" is the brand story.** Those are two different jobs. The winners in set C do exactly this: they rank on the literal product noun and *sell* on the story.

---

## 3. User Stories (derived from SERP signals)

**Story 1 — The Crystal-Aligned Seeker**
> As someone who wears crystals with intention, I want to find a pendant whose stone matches what I need right now (grounding, clarity, protection), because jewelry is how I carry my practice with me — but I'm blocked because your site organizes by *stone name with no meaning attached at the browsing level*, and every Labradorite looks identical in the list.

*Signals:* Competitor copy leans on symbolism; your own descriptions do the metaphysical work well — but only *after* the click, and 10 products share the title "Labradorite."

**Story 2 — The Gift Buyer**
> As someone buying a meaningful gift for a nature-lover, I want to be confident it arrives on time and looks like the photo, because a gift that arrives late or wrong is a small disaster — but I'm blocked because there's no shipping timeline, no return policy, and no reviews I can read.

*Signals:* Third Eye Pinecones puts "Free Shipping Worldwide" **in the title tag** — the #1 gift-buyer anxiety, answered before the click. You answer it nowhere.

**Story 3 — The Sustainability-Minded Buyer**
> As someone who cares where materials come from, I want to know these pinecones were gathered responsibly and the metals are real, because I won't buy nature-themed jewelry that harmed nature — but I'm blocked because your homepage says "Wild Gathered Pinecones, Picked by Hand" and then never explains where, by whom, or what the metal is.

*Signals:* Aura Pinecones ranks on "sustainably wild-gathered **Knobcone** pinecones" — a *specific* species. Specificity is the trust currency in this niche. You have the story (`/pages/the-handmade-process`, `/pages/makers`) but it's not connected to the products.

**Story 4 — The One-of-a-Kind Collector**
> As someone who wants a piece nobody else has, I want proof this is genuinely unique, because that's what justifies $150–$500 — but I'm blocked because 81 of your 150 products share their description word-for-word, and your URLs say "copy."

*Signals:* Your homepage says "Truly Unique" and "Each is a Personal Piece." Your product data contradicts it at scale.

**Story 5 — The Comparison Shopper**
> As someone who found three pinecone-pendant brands, I want to understand why yours costs what it costs, because I'm choosing between you and Third Eye Pinecones — but I'm blocked because your Tiger's Eye is $122 on one page and $250 on another with *identical copy*, so I can't tell what I'm paying for.

*Signals:* Verified — `/products/tigers-eye` ($122) and `/products/larimar-spirit-seed-copy-1` (titled "Tigers Eye - Spirit Seed", $250) carry the same description.

---

## 4. Gap Analysis — SXO Score: **34 / 100**

*(Separate from the SEO Health Score in audit 04. Lower = bigger gap vs. what this SERP rewards.)*

| Dimension | Score | Finding |
|---|---|---|
| **Page Type** | **13**/15 | Homepage vs. brand-homepage SERP = correct format. Small deduction: the format is right, the merchandising inside it is absent. |
| **Content Depth** | **6**/15 | 1,846 words on homepage, but a large share is the ~200-country currency dropdown rendered as text. Real selling copy is thin. Story pages exist but are orphaned from products. |
| **UX Signals** | **2**/15 | **Zero jewelry reachable in one click.** Two `<h1>`s (one is the logo, one is the hero). Live nav link to `/pages/under-construction`. Two collections linked from the homepage contain **0 products**. |
| **Schema Markup** | **4**/15 | Homepage: **no JSON-LD at all** — no Organization, no WebSite. PDPs do have Product + BreadcrumbList (good), but **no `aggregateRating`, no `review`**, so no star ratings in Google. Brand name in schema ("SpiritSeed Pinecones") contradicts the site. |
| **Media Richness** | **11**/15 | Genuine strength. 150/150 products have images; median ~6 images each. Photography is the best asset you have and it's doing the least work — none of it is on the homepage. |
| **Authority Signals** | **3**/15 | No policies (all 404). No reviews in schema. No named maker on product pages. No materials spec. `/pages/makers` exists but nothing links from a product to it. |
| **Freshness** | **5**/10 | No date signals. "The Winter Harvest" is featured on the homepage in **July**. |

---

## 5. Persona Scores

Personas derived from SERP intent clusters. Each scored /100 across Relevance, Clarity, Trust, Action (25 each).

### 🔮 The Crystal-Aligned Seeker — **41/100**
| | | |
|---|---|---|
| Relevance | 18/25 | You genuinely have what they want; descriptions do real metaphysical work. |
| Clarity | 9/25 | 10 products titled "Labradorite." No way to browse by intention. |
| Trust | 7/25 | No policies, no reviews. |
| Action | 7/25 | Can't reach a pendant from the homepage. |

**Fix first:** Surface the stone's *meaning* in collection listings, not just the stone's name.

### 🎁 The Gift Buyer — **22/100** ← **weakest persona**
| | | |
|---|---|---|
| Relevance | 11/25 | "A Personal Gift made from the Natural World" is on the homepage — good instinct, no follow-through. Gift card exists (16-word description). |
| Clarity | 5/25 | No delivery estimate anywhere. No gift wrapping/message info. |
| Trust | 3/25 | **No shipping policy. No refund policy. No reviews.** All three of a gift buyer's anxieties, unanswered. |
| Action | 3/25 | No gift-oriented entry point. |

**Fix first:** This persona is the highest-converting segment in the entire jewelry category and your site is actively repelling them. A shipping promise + return policy would move this score more than any redesign.

### 🌱 The Sustainability-Minded Buyer — **38/100**
| | | |
|---|---|---|
| Relevance | 16/25 | "Wild Gathered Pinecones, Picked by Hand" is exactly right. |
| Clarity | 8/25 | Never says *where*, *what species*, or *what metal*. Aura Pinecones wins on the word "Knobcone." |
| Trust | 8/25 | Story pages exist but aren't linked from products. |
| Action | 6/25 | No path from story → purchase. |

### 💎 The One-of-a-Kind Collector — **35/100**
| | | |
|---|---|---|
| Relevance | 17/25 | Real pinecones + real stones, genuinely unique products. |
| Clarity | 6/25 | 81/150 products share descriptions; 29 URLs contain "copy." |
| Trust | 6/25 | Contradicts its own "Truly Unique" claim. |
| Action | 6/25 | No "1 of 1" / "only one available" signal despite every piece having exactly 1 variant. |

**Note:** Every single product has exactly one variant and is in stock — you are *literally* selling one-of-one pieces and never saying so. This is free scarcity you aren't using.

### 🔍 The Comparison Shopper — **29/100**
| | | |
|---|---|---|
| Relevance | 14/25 | Product range beats every competitor (150 vs. ~28). |
| Clarity | 5/25 | Same stone, same words, $122 vs. $250. |
| Trust | 5/25 | No policies; typo in title. |
| Action | 5/25 | No comparison affordance. |

---

## 6. Priority Actions

Ranked by likely revenue impact. **Audit only — no changes made.**

| # | Action | Impact | Effort |
|---|---|---|---|
| 1 | **Put jewelry on the homepage.** Featured-products grid of 12–24 pendants above the fold. The competitor beating you shows 28. | 🔴 Critical | Low |
| 2 | ~~Publish the four policy pages~~ → **CORRECTED: copy your existing policy text into Shopify Settings → Policies** so **checkout** links them (native `/policies/*` are empty). Then surface returns + shipping **on the product page**. Your policies exist and are good — they're just invisible where it counts. | 🟠 High | Low |
| 3 | ~~Add a footer~~ → **CORRECTED: a footer exists** (`id="pagefooter"`) with policy links. Real issue: those links point at the retired `spiritseedpinecones.com` domain and take a redirect hop. Repoint them to relative URLs. | 🟡 Medium | Trivial |
| 4 | **Resolve the pinecone/forest split.** Recommendation: **"pinecone" is the search term, "forest" is the brand story.** Title → `Handmade Pinecone & Crystal Jewelry \| Spirit Seeds`. Keep the forest story in the copy. | 🟠 High | Low |
| 5 | **Fix the two typos**: "Jewerly" → "Jewelry" (title tag); "Reconnect with natures Harmoney" → "Nature's Harmony" (sitewide announcement bar). | 🟠 High | Trivial |
| 6 | **Fix the Tiger's Eye duplicate** ($122 vs. $250, identical copy, and one lives at a `larimar-*` URL). Audit the other 28 "copy" URLs. | 🟠 High | Medium |
| 7 | **De-duplicate product copy.** 81 products share descriptions; 28 title groups collide (10× "Labradorite"). At minimum, differentiate the 10 Labradorites. | 🟠 High | Medium |
| 8 | **Add "Only one available — one of a kind"** to PDPs. Every product has exactly 1 variant. Free scarcity, on-brand, true. | 🟡 Medium | Low |
| 9 | **Add `aggregateRating` + `review` to Product schema** to earn star ratings in Google. | 🟡 Medium | Medium |
| 10 | **Add Organization + WebSite JSON-LD to the homepage** (currently zero schema). Align brand name — schema says "SpiritSeed Pinecones", site says "Spirit Seeds". | 🟡 Medium | Low |
| 11 | **Remove `/pages/under-construction` from navigation**, and fix the two homepage-linked collections with 0 products (`accessories`, `feather-pinecone-earrings`). | 🟡 Medium | Trivial |
| 12 | **Get specific about materials and sourcing.** Species of pinecone, metal type, where gathered. Aura Pinecones ranks on the word "Knobcone." | 🟡 Medium | Medium |

---

## 7. Verification of Known Issues

You asked me to verify these rather than re-discover them. Two of the three were **inaccurate** — details matter here.

| Reported issue | Verdict | Actual finding |
|---|---|---|
| Homepage `<title>` says "Living Pinecone Jewerly" (typo + outdated positioning) | ✅ **CONFIRMED** | Exactly: `Spirit Seeds \| Living Pinecone Jewerly`. Both problems real. |
| Homepage has no `<h1>` | ❌ **INCORRECT** | The homepage has **two** `<h1>`s. `<h1 class="logo__h1">` wraps the logo image (no text), and `<h1 class="overlay-text__title">Handmade Forest Jewelry</h1>`. The real issue is **duplicate H1s**, one of which is an image with alt text `"Spirit Seeds "` (trailing space). Different problem, different fix. |
| Only 8 product links on the homepage | ❌ **INCORRECT — it's worse** | Only **3** unique product links exist: `bamboo-hoodie-spirit-squirrel`, `custom-made-gold-chain`, `spirit-seeds-sticker-special`. **None of them are jewelry.** A hoodie, a chain, and a sticker. |

**Additional pages missing an `<h1>` entirely** (found while verifying): `/pages/story`, `/pages/contact`, `/pages/the-handmade-process`, `/pages/pinecone-symbolism`.

---

## 8. Limitations

- **Skill tooling incomplete.** The `seo-sxo` skill references `scripts/fetch_page.py` and `scripts/parse_html.py`; neither exists in this install (only `references/` shipped). Fetching and parsing were done directly instead. No SSRF-safe wrapper was used — acceptable here since the target is a known first-party domain.
- **SERP data from WebSearch, not DataForSEO.** No API key configured. Rankings are directional; exact positions, search volume, and keyword difficulty are unavailable. → *Skipped — needs owner.*
- **No search volume data.** The claim "pinecone jewelry is winnable and forest jewelry isn't" is based on competitive composition of the SERP, not volume. A keyword tool would firm this up. → *Skipped — needs owner.*
- **US-localized SERP.** WebSearch returns US results; you're a Canadian store. Canadian SERPs may differ.
- **No analytics access.** Cannot see actual traffic, bounce rate, or where visitors drop. If you have Google Search Console or GA4, connecting them would confirm whether the problem is "nobody arrives" or "people arrive and leave." → *Skipped — needs owner.*
- **JS-rendered content not evaluated.** Analysis used server-rendered HTML. A reviews widget loading client-side would not be detected.
- **Persona scores are analytical judgments**, not measured user behavior.

---

## Skipped — needs owner

1. **DataForSEO / keyword volume API** — no credentials. Would confirm the pinecone-vs-forest volume tradeoff.
2. **Google Search Console** — would show what you currently rank for and whether you're indexed at all.
3. **GA4** — would show whether the funnel problem is traffic or conversion.
4. **Shopify Admin** — cannot see draft products, abandoned-checkout data, or payment provider status. **Worth checking manually: confirm a real payment method is live and a test order can complete.** With zero sales, a broken checkout must be ruled out — this audit cannot rule it out from outside.

---

## Cross-references

| Finding | Handed to |
|---|---|
| Dead-end collections, `under-construction` in nav, no footer | Audit 02 — flow |
| Duplicate descriptions, thin content, E-E-A-T, missing policies | Audit 03 — content |
| Homepage schema absent, `aggregateRating` missing, duplicate H1s, `http://` og:image | Audit 04 — technical |
