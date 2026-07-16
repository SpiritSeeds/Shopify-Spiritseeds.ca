# Audit 04 — Full Technical SEO Audit

**Site:** https://spiritseeds.ca
**Date:** 16 July 2026
**Business type detected:** E-commerce (Shopify) — handmade jewelry, single location (Okanagan / Vancouver, BC — see finding T-12), 150 products
**Method:** Live HTTP inspection of all page types, full sitemap crawl (184 URLs), and **real browser measurement via Playwright + Chrome** (desktop 1440×900 and iPhone 13 emulation) for Core Web Vitals, DOM, and JS-rendered content.

---

## Executive Summary (plain language)

Short version: **the technical foundation of your store is fine. Your site is fast, secure, and Google can crawl it properly.** Speed is not why you have no sales — I measured it, and it's genuinely good. So we can stop worrying about that one.

What *is* wrong is smaller and stranger: Google is being fed four junk pages, your policy links take a detour through your old website address, your review app is showing fake-looking star ratings that aren't real reviews, and none of your photos are labelled.

**This audit also overturned findings from my three earlier reports. I got two things badly wrong and I've corrected them — details at the end. Please read that section; it changes what you should fix first.**

### 1. Your site speed is good — genuinely. Stop worrying about it.

**What's wrong:** Nothing. Measured with a real browser: homepage loads its main content in **1.6 seconds** on desktop and **0.64 seconds** on mobile. Visual stability (things jumping around as the page loads) scores a **perfect 0**. All four pages I tested pass Google's Core Web Vitals.

**Why it matters:** This eliminates a whole category of suspect. A lot of "why no sales" advice starts with "your site is too slow" — yours isn't. The problem is elsewhere, which is useful to know.

**How big a deal:** 🟢 **This is good news.** One caveat: you're loading **2.4 MB of JavaScript** and calling out to **20 different third-party companies** on every page view. It's fast anyway, but that's a lot of weight for no benefit (see #3).

### 2. Google is being handed four broken pages on a plate

**What's wrong:** Your sitemap — the map you give Google — lists 14 pages. **Four of them shouldn't be there:** `/pages/under-construction` ("We're building something exciting!"), `/pages/about` (completely empty), `/pages/amethyst` (completely empty), and `/pages/repairs` (a word-for-word duplicate of `/pages/repairs-and-warranty`).

**Why it costs sales:** You're actively telling Google "please index my under-construction page and two blank pages." That's ~29% of your submitted pages being junk. Google judges site quality partly on the *proportion* of thin pages — and this drags on everything else you publish.

**How big a deal:** 🟠 **High.** Five minutes to fix in Shopify admin.

### 3. Your review app shows fake-looking star ratings that aren't real reviews

**What's wrong:** You have a review app installed (**Fera.ai**) loading on every page. On the homepage it renders **77 elements whose CSS classes literally contain the word `placeholder`** — `fera-storeRating-widget-placeholder`, `fera-placeholder fera-stars`. The ★★★★★ stars a visitor sees are the app's *skeleton loading state*, not real ratings. On product pages, Fera renders **nothing at all** — no reviews, no star rating, no "write a review" button.

**Why it costs sales:** A shopper sees five-star ratings with no reviews behind them. Best case it reads as broken; worst case as dishonest — which is corrosive for a handmade brand selling on authenticity. Meanwhile you're paying the page-weight cost of two extra third-party connections (`cdn.fera.ai`, `api.fera.ai`) for a feature that displays nothing.

**How big a deal:** 🟠 **High.** Either configure Fera properly or remove it. The current state is the worst of both.

### 4. Every policy link sends customers through your old website first

**What's wrong:** Your footer policy links are hard-coded to **`spiritseedpinecones.com`** — your retired domain — e.g. `<a href="https://spiritseedpinecones.com/pages/privacy-policy">`. They do work (they redirect), but every click takes a detour. Separately, your Privacy Policy names a **third** domain, `www.spirit-seeds.com`, which **doesn't exist at all** — I tried; it fails to connect.

**Why it costs sales:** Mostly it's an SEO leak — link value bleeds through the redirect. But a legal page citing a dead website is the kind of detail that makes a careful shopper pause.

**How big a deal:** 🟡 **Medium.** Simple menu edit.

### 5. Google can't see any of your photographs

**What's wrong:** 62 of 63 homepage images and 58 of 59 product images have **empty alt text**. (Repeated from audit 03 because it's a technical fix and belongs in the technical work.)

**Why it costs sales:** Google Images is a major discovery channel for jewelry, and your photography is your best asset. Right now it's invisible to search.

**How big a deal:** 🟠 **High.**

---

## SEO Health Score: **49 / 100**

*(Separate from the SXO Gap Score of 34/100 in audit 01. This one measures technical compliance; that one measures strategic fit. You can — and do — score middling on both for different reasons.)*

| Category | Weight | Score | Weighted | Notes |
|---|---|---|---|---|
| Technical SEO | 22% | 70 | 15.4 | Solid foundation; index bloat and duplicate pages drag it |
| Content Quality | 23% | 38 | 8.7 | From audit 03 — copied product copy, duplicates |
| On-Page SEO | 20% | 40 | 8.0 | Title typo, duplicate H1, 4 pages with no H1 |
| Schema | 10% | 45 | 4.5 | PDP schema good; homepage has none; no ratings |
| Performance (CWV) | 10% | 75 | 7.5 | 🟢 Measured good; heavy JS is the only knock |
| AI Search Readiness | 10% | 40 | 4.0 | Infra present (auto-generated); content not structured |
| Images | 5% | 20 | 1.0 | ~Zero alt text |
| **TOTAL** | | | **49** | |

---

## Technical SEO

### ✅ What's working (don't touch)

| Check | Result |
|---|---|
| HTTPS | ✅ Valid, enforced |
| HSTS | ✅ `max-age=7889238` |
| CSP | ✅ `block-all-mixed-content; frame-ancestors 'none'; upgrade-insecure-requests` |
| X-Content-Type-Options | ✅ `nosniff` |
| X-Frame-Options | ✅ `DENY` |
| Compression | ✅ Brotli (`content-encoding: br`) |
| CDN | ✅ Cloudflare |
| Domain consolidation | ✅ All four variants 301 → `https://spiritseeds.ca/` (`http://`, `www.`, `spiritseedpinecones.com`, `spiritseed-pinecones.myshopify.com`) |
| Canonicals | ✅ Correct and self-referencing on every page type tested |
| Paginated canonicals | ✅ `?page=2` self-canonicals (correct modern practice) |
| robots.txt | ✅ Standard Shopify rules; `/cart`, `/checkout`, `/account`, `/admin` disallowed; faceted `sort_by` and multi-filter URLs blocked |
| Sitemap | ✅ Valid index, 5 children, 184 URLs |
| Viewport | ✅ `width=device-width,initial-scale=1.0` |
| `<html lang>` | ✅ `en` |
| Charset | ✅ Declared |
| Mobile overflow | ✅ None (tested iPhone 13 — no horizontal scroll) |

### ❌ Issues

| ID | Severity | Issue | Evidence |
|---|---|---|---|
| **T-1** | 🟠 High | **Index bloat: 4 of 14 sitemap pages are junk.** `/pages/under-construction`, `/pages/about` (empty), `/pages/amethyst` (empty), `/pages/repairs` (duplicate). All return 200, all indexable, all in `sitemap_pages_1.xml`. | Sitemap crawl + fetch of each |
| **T-2** | 🟠 High | **Duplicate page.** `/pages/repairs` (2,001 words) vs `/pages/repairs-and-warranty` (2,003 words) — same core text, both self-canonical, both in sitemap. Classic duplicate-content split. | Text comparison: core body identical |
| **T-3** | 🟠 High | **Empty pages indexable.** `/pages/about` and `/pages/amethyst` render only an `<h1>` and an empty rich-text div: `<h1 class="majortitle">About</h1> </div> <div class="rte"> </div>`. ~23–32 words each, all boilerplate. | Live HTML |
| **T-4** | 🟡 Medium | **Old-domain links in the footer.** Policy links hard-coded to the retired domain, costing a 301 hop each. | `<a href="https://spiritseedpinecones.com/pages/privacy-policy" class="no-wrap">Privacy Policy</a>` |
| **T-5** | 🟡 Medium | **Dead domain cited in the Privacy Policy.** `www.spirit-seeds.com` — DNS does not resolve ("Unable to connect"). | Privacy Policy: *"our website, located at www.spirit-seeds.com"* |
| **T-6** | 🟡 Medium | **Shopify native `/policies/*` all 404.** `refund-policy`, `privacy-policy`, `terms-of-service`, `shipping-policy`. **Shopify's checkout auto-links these** — so at checkout, the customer sees no policies. Your real policies live at custom `/pages/*` URLs that checkout doesn't know about. | 4× `GET /policies/*` → 404 |
| **T-7** | 🟡 Medium | **Search results pages are indexable.** `/search?q=opal` returns 200 with a self-canonical and no `noindex`. Risk of index bloat from crawled search URLs. | Live fetch |
| **T-8** | 🟢 Low | **`referrer-policy` header absent.** | Response headers |
| **T-9** | 🟢 Low | **`permissions-policy` header absent.** | Response headers |
| **T-10** | 🟢 Low | **No `hreflang`** despite a currency switcher offering ~200 countries. Single-language store, so this is correct today — flag only if localized storefronts are added. | |
| **T-11** | 🟡 Medium | **`og:image` served over `http://`** on an HTTPS page. CSP `upgrade-insecure-requests` mitigates it in-browser, but social scrapers may not upgrade. | `og:image: http://spiritseeds.ca/cdn/shop/files/IMG_2632-Edit-Edit_...jpg` |
| **T-12** | 🟡 Medium | **Contradictory business location.** Footer says *"Okanagan, British Columbia based"*; the Shipping policy says *"when your piece(s) leave our **Vancouver** studio"*. Those are ~400 km apart. Inconsistent NAP harms local trust and local SEO. | Footer vs. `/pages/shipping-and-returns` |

---

## Performance (Core Web Vitals) — measured, not estimated

Real Chrome, Playwright-driven. **Lab data on a fast connection — see Limitations.**

| Page | Device | LCP | CLS | FCP | TTFB | Verdict |
|---|---|---|---|---|---|---|
| Homepage | Desktop | **1,600ms** ✅ | **0** ✅ | 1,212ms | 93ms | Pass |
| Homepage | iPhone 13 | **644ms** ✅ | **0** ✅ | 452ms | 88ms | Pass |
| Product (labradorite) | Desktop | **1,976ms** ✅ | **0** ✅ | 568ms | 312ms | Pass |
| Collection (pinecone-pendants) | iPhone 13 | **2,008ms** ✅ | **0** ✅ | 700ms | 88ms | Pass |

**Thresholds:** LCP ≤2,500ms good · CLS ≤0.1 good. **All four pages pass both.** CLS of exactly 0 across every page is genuinely excellent and rare — the Garrick theme reserves image dimensions properly. **Do not let anyone "optimize" this away.**

### Weight and third-party load

| Metric | Homepage | PDP | Collection (mobile) | Budget | Verdict |
|---|---|---|---|---|---|
| Requests | 249 | 291 | 217 | — | Heavy |
| Transferred | 3.60 MB | 3.08 MB | 2.53 MB | <2 MB | ❌ Over |
| **JavaScript** | **2,464 KB** | 1,643 KB | 1,537 KB | <500 KB | ❌ **~5× over** |
| Images | 351 KB | 462 KB | 334 KB | — | ✅ Efficient (WebP/AVIF) |
| Fonts | 285 KB | 528 KB | 251 KB | <200 KB | ⚠️ Over |
| **DOM nodes** | **4,344** | 4,434 | **5,376** | <1,500 | ❌ **~3× over** |
| Long tasks | 1 | 1 | 1 | — | ✅ Fine |

**Third-party hosts on the homepage: 20.** Notable: `cdn.fera.ai` + `api.fera.ai` (reviews — showing nothing, see S-3), `shopify.privy.com` + `widget.privy.com` + `api.privy.com` (email popup — **rendered 0 nodes, no popup appeared**), `connect.facebook.net`, `static.doubleclick.net`, `googleads.g.doubleclick.net`, `www.youtube.com` + `i.ytimg.com` + `googlevideo.com` (video embed), `cdn.nfcube.com` (custom cursor), `cdnjs.cloudflare.com`.

**The read:** you're carrying ~2.4 MB of JavaScript and 20 third-party connections for apps that currently render **nothing visible** (Fera shows placeholders; Privy shows no popup). Your speed survives it because Cloudflare and the theme are doing a good job — but it's pure overhead, and it's the reason your DOM is 3× the recommended size.

**The likely DOM culprit:** the currency selector renders ~200 countries as DOM nodes on every page (also the reason your homepage "1,846 words" is really 490 — audit 03, finding #10).

---

## On-Page SEO

| ID | Severity | Issue | Evidence |
|---|---|---|---|
| **O-1** | 🔴 Critical | **Title tag typo + wrong positioning.** | `<title>Spirit Seeds \| Living Pinecone Jewerly</title>` |
| **O-2** | 🟠 High | **Duplicate `<h1>` on homepage.** Two H1s: the logo image wrapper and the hero. | `<h1 class="logo__h1"><a...><img alt="Spirit Seeds " ...></a></h1>` and `<h1 class="overlay-text__title">Handmade Forest Jewelry</h1>` |
| **O-3** | 🟠 High | **Four pages with no `<h1>` at all.** | `/pages/story`, `/pages/contact`, `/pages/the-handmade-process`, `/pages/pinecone-symbolism` |
| **O-4** | 🟠 High | **Meta description sells mood, not product.** No product noun, no commercial hook. Competitor: *"Organic Pendants Crafted from the World's Densest Pinecone."* | `<meta name="description" content="Carry the stillness of the forest wherever you go.">` |
| **O-5** | 🟠 High | **28 duplicate product titles across 76 products** (10× "Labradorite"). Duplicate `<title>` tags at scale. | `products.json` |
| **O-6** | 🟡 Medium | **Logo alt text has a trailing space** — `alt="Spirit Seeds "`. Appears sitewide. | Homepage + PDP |
| **O-7** | 🟡 Medium | **Homepage internal linking to products: 3** (hoodie, chain, sticker). **Confirmed after JavaScript execution** — not a rendering artifact. 147 jewelry products get zero homepage link equity. | Playwright, post-JS: 3 product links |
| **O-8** | 🟡 Medium | **Story pages orphaned from products** — no contextual links from PDPs to `/pages/the-handmade-process` etc. beyond global nav. | |

---

## Schema & Structured Data

### ✅ Present

**Product pages** emit valid `Product` + `BreadcrumbList` JSON-LD:
```json
{ "name": "Labradorite", "sku": "PN021",
  "brand": { "@type": "Brand", "name": "SpiritSeed Pinecones" },
  "offers": [{ "@type": "Offer", "sku": "PN021",
    "availability": "http://schema.org/InStock",
    "price": 155, "priceCurrency": "CAD",
    "seller": { "@type": "Organization", "name": "Spirit Seeds " } }] }
```
This is **better than all three SERP competitors**, none of whom emit Product schema at all. Real competitive advantage — keep it.

### ❌ Issues

| ID | Severity | Issue | Evidence |
|---|---|---|---|
| **S-1** | 🟠 High | **Homepage has zero JSON-LD.** No `Organization`, no `WebSite`, no `SearchAction`. Google has no structured statement of who you are. | 0 `ld+json` blocks on `/` |
| **S-2** | 🟠 High | **No `aggregateRating` / `review` in Product schema** → no star ratings in Google results. `"review": ABSENT`. | PDP JSON-LD |
| **S-3** | 🟠 High | **Fera review app renders placeholders only.** Homepage: 77 nodes, classes `fera-storeRating-widget-placeholder`, `fera-placeholder fera-stars`, visible text `★★★★★` ×5. PDP: 1 node, **zero** review UI, `"hasWriteReview": false`, `"starRuns": 0`. | Playwright post-JS |
| **S-4** | 🟡 Medium | **Brand-name inconsistency in schema.** `brand.name` = `"SpiritSeed Pinecones"`; `seller.name` = `"Spirit Seeds "` (trailing space); site says "Spirit Seeds"; footer says "Spirit Seeds Pinecones". Four variants — entity confusion. | PDP JSON-LD |
| **S-5** | 🟡 Medium | **`BreadcrumbList` schema present but no breadcrumb UI rendered.** Machine-readable path exists, human one doesn't. | PDP HTML: no breadcrumb `<nav>` |
| **S-6** | 🟡 Medium | **No `Organization` schema** → no Knowledge Panel eligibility, no logo/social linkage. | |
| **S-7** | 🟢 Low | **No `FAQPage` schema.** `/pages/shipping-and-returns` is *already written in Q&A format* ("Does Spirit Seeds ship to P.O. boxes?") — FAQ schema is nearly free here. | |
| **S-8** | 🟢 Low | **No `Person` schema for Tristan** despite a named maker on `/pages/makers`. | |

---

## Images

| Metric | Homepage | PDP |
|---|---|---|
| `<img>` tags | 63 | 59 |
| Missing `alt` attribute | 0 | 0 |
| **Empty `alt=""`** | **62** | **58** |
| Non-empty alt | 1 (`"Spirit Seeds "`) | 1 (`"Spirit Seeds "`) |

- ✅ **Formats are modern** — WebP and AVIF served; images are only ~350 KB of a 3.6 MB page. Genuinely well optimized.
- ✅ **Lazy loading** — 79 lazyload instances; 6 preload hints.
- ✅ **No CLS from images** — dimensions reserved correctly (CLS = 0).
- ❌ **Alt text is ~100% empty.** The single biggest missed channel: 150 products × ~6 images = ~900 photographs invisible to Google Images.

---

## AI Search Readiness

### ✅ Present (Shopify auto-generates these — no credit, but no harm)

| Asset | Status |
|---|---|
| `/llms.txt` | ✅ 200 — *"# Agent Instructions — Spirit Seeds"* |
| `/agents.md` | ✅ 200 — same content |
| `/.well-known/ucp` | ✅ 200 — UCP v2026-04-08 |
| UCP/MCP endpoint | ✅ `/api/ucp/mcp` — agentic checkout supported |
| `sitemap_agentic_discovery.xml` | ✅ Present |
| `/ai.txt` | 404 (non-standard; ignore) |

Your store is **already wired for AI shopping agents** — Shopify did this for you. An agent can query your catalogue and check out. That's real and it's free.

### ❌ But the content isn't citable

| ID | Issue |
|---|---|
| **A-1** | No `Organization` schema — AI can't resolve "Spirit Seeds" as an entity |
| **A-2** | Brand named four different ways across the site |
| **A-3** | No FAQ schema despite Q&A-formatted content already existing |
| **A-4** | No dates on any content — freshness unassessable |
| **A-5** | Product descriptions are copied text (audit 03) — AI won't cite what it's seen on 50 other domains |
| **A-6** | Broken heading hierarchy (duplicate H1s, missing H1s) makes passage extraction unreliable |

**The opportunity:** `/pages/pinecone-symbolism` (908 words on the pineal gland connection) answers a question people genuinely ask AI assistants. With question-headings + FAQ schema it's a realistic citation win, and it attracts exactly the buyer predisposed to your product.

---

## ⚠️ Corrections to earlier audits in this suite

**I got two significant things wrong in audits 01–03. Both are corrected below, and both change the priority order. I'd rather flag this loudly than let you act on bad information.**

### ❗ Correction 1 — "You have no policy pages" was WRONG

Audits 01, 02, and 03 all reported that you have **no refund/shipping/privacy/terms policies**, and ranked "publish the policy pages" as the #1 or #2 fix. **That was incorrect.**

**What I did wrong:** I checked Shopify's *native* policy URLs (`/policies/refund-policy` etc.), which do 404 — and concluded the policies didn't exist. I never checked for **custom pages**. The sitemap revealed them.

**The truth:**

| Page | Status | Words |
|---|---|---|
| `/pages/shipping-and-returns` | ✅ **Exists** | 1,012 |
| `/pages/terms-and-conditions` | ✅ **Exists** | 3,019 |
| `/pages/privacy-policy` | ✅ **Exists** | 1,159 |

**And they are linked in the footer on every page.** More than that — **they're good.** Your shipping and returns page has a **14-day return and exchange window**, holiday extension to Jan 5, a full shipping rate table (Domestic Standard 3–7 days $10, Express 1 day $25, International 5–10 days $40), 2-day production time, international duty terms, a complete RMA process, and a contact email (`spiritseedspinecones@gmail.com`). That's a **professionally written policy** that most small Shopify stores don't have.

**My "no email or phone published anywhere" claim (audit 03) was also wrong** — `spiritseedspinecones@gmail.com` is published in the returns policy.

**What IS still true, and what should replace those findings:**

| Real finding | Severity |
|---|---|
| **Shopify's native `/policies/*` are empty → your checkout page shows no policy links.** Your policies exist but the one place Shopify auto-links them is blank. This is the real trust gap, and it's at the most critical moment. (T-6) | 🟠 High |
| **Policies are footer-only.** Not surfaced on product pages or in the cart, where the "what if it doesn't fit?" question actually occurs. | 🟠 High |
| **Every policy link routes through the retired `spiritseedpinecones.com` domain.** (T-4) | 🟡 Medium |
| **The Privacy Policy cites a dead domain** (`www.spirit-seeds.com`). (T-5) | 🟡 Medium |
| **Location contradiction**: footer "Okanagan" vs. policy "Vancouver studio". (T-12) | 🟡 Medium |
| **Your shipping isn't free and isn't mentioned pre-checkout.** $10 domestic / $40 international, disclosed only in a footer page. Your top competitor puts *"Free Shipping Worldwide"* in their **title tag**. | 🟠 High |
| **The contact email is a Gmail address using the retired brand name** (`spiritseedspinecones@gmail.com`) — weak trust signal for a $500 purchase. | 🟡 Medium |

**Net effect:** this is genuinely *good news*. You are much closer to trustworthy than the earlier audits implied. The work is **surfacing and rewiring** what you already wrote — not writing it.

### ❗ Correction 2 — "No review app is installed" was WRONG

Audit 03 said no review app exists. **Fera.ai is installed** (`cdn.fera.ai`, `api.fera.ai` load on every page).

**But the corrected finding is arguably worse:** Fera renders **only placeholder skeletons** on the homepage (77 nodes with `placeholder` in their class names, showing ★★★★★) and **nothing at all** on product pages. So you're paying the performance cost of a review platform that displays fake-looking stars and zero actual reviews. See S-3.

### ✅ Correction 3 — already applied to audit 02

The Repairs & Warranty page **does** have a working repair request link (an external Notion form). Corrected in `02-flow.md` on 16 Jul.

### ✅ Confirmed, not overturned

- **Homepage links to only 3 products (hoodie, chain, sticker) — verified again with JavaScript fully executed.** This remains the single biggest finding in the suite.
- **`/pages/about` is empty** — confirmed; also `/pages/amethyst`.
- **Duplicate/copied product descriptions** — confirmed.
- **"you may also like" DOES render client-side** on PDPs (13 product links post-JS, via a recommendations app). Audit 02 flagged this as unverifiable; it works. Not a defect.

---

## Prioritized Action Plan

**Audit only — nothing changed.**

### 🔴 Critical (fix immediately)

| # | Action | Effort |
|---|---|---|
| 1 | **Put a featured-jewelry grid on the homepage.** 147 products have zero homepage links — confirmed post-JS. | Low |
| 2 | **Fix the title tag**: `Spirit Seeds \| Living Pinecone Jewerly` → e.g. `Handmade Pinecone & Crystal Jewelry \| Spirit Seeds`. | Trivial |

### 🟠 High (within a week)

| # | Action | Effort |
|---|---|---|
| 3 | **Fill Shopify's native policy pages** (Settings → Policies) — paste in your existing text so **checkout** links them. This is the real version of the "policies" finding. | Low |
| 4 | **Surface returns + shipping on the product page.** You have a 14-day return policy and a lifetime warranty and you're hiding both. Competitor puts free shipping in their title tag. | Low |
| 5 | **Fix or remove Fera.** It shows placeholder stars and zero reviews. Either configure it (and add `aggregateRating`) or uninstall and reclaim the page weight. | Low |
| 6 | **Remove the 4 junk pages from the sitemap/index**: `under-construction`, `about` (empty), `amethyst` (empty), `repairs` (duplicate). Delete or `noindex` + redirect. | Low |
| 7 | **Add alt text to product images.** ~900 photos currently invisible to Google Images. | Medium |
| 8 | **Add `Organization` + `WebSite` JSON-LD to the homepage** (currently zero schema). | Low |
| 9 | **Fix the duplicate H1** on the homepage and **add H1s** to the 4 pages missing one. | Low |
| 10 | **Rewrite the meta description** to name the product. | Trivial |

### 🟡 Medium (within a month)

| # | Action | Effort |
|---|---|---|
| 11 | Repoint footer policy links from `spiritseedpinecones.com` → relative `/pages/*` URLs. | Trivial |
| 12 | Fix the dead `www.spirit-seeds.com` reference in the Privacy Policy. | Trivial |
| 13 | Resolve the **Okanagan vs. Vancouver** location contradiction. | Trivial |
| 14 | Unify the brand name across schema, footer, and site (4 variants today). | Low |
| 15 | Differentiate 28 duplicate product titles (10× "Labradorite"). | Medium |
| 16 | `noindex` search result pages. | Low |
| 17 | Fix `og:image` to `https://`. | Trivial |
| 18 | Render breadcrumb UI (schema already claims it). | Low |
| 19 | Add `FAQPage` schema to `/pages/shipping-and-returns` — already in Q&A format. | Low |
| 20 | Trim third-party JS. Privy renders no popup; Fera renders nothing. ~2.4 MB of JS for invisible features. | Medium |
| 21 | Reduce DOM size (4,344 → <1,500). The ~200-country currency selector is the main driver. | Medium |
| 22 | Move the contact email off Gmail/old-brand → `hello@spiritseeds.ca`. | Low |

### 🟢 Low (backlog)

| # | Action |
|---|---|
| 23 | Add `referrer-policy` and `permissions-policy` headers (Shopify limits control here). |
| 24 | Remove the trailing space in `alt="Spirit Seeds "`. |
| 25 | Add `Person` schema for Tristan. |
| 26 | Reduce font payload (528 KB on PDP). |

---

## Skipped — needs owner

1. **Google Search Console** — no access. Cannot see actual indexation status, impressions, clicks, average position, or manual actions. **This is the single highest-value thing you could connect.** It would tell us definitively whether your pages are even indexed — which, with zero sales, is a real possibility this audit cannot rule out from outside.
2. **Google Analytics 4** — no access. Cannot see traffic volume, sources, or where visitors drop. **The central open question — "does nobody visit, or do people visit and not buy?" — cannot be answered without this.** Everything in all four audits assumes the second; if it's the first, the priority order changes.
3. **CrUX field data** — no API key. My Core Web Vitals are **lab measurements from a fast connection on a real Chrome**, not field data from your actual users on real networks. Lab numbers are typically optimistic. Directionally, LCP 0.6–2.0s and CLS 0 have a lot of headroom, so I'm confident the "your site is fast" conclusion holds — but field data would confirm it.
4. **Lighthouse** — not installed; no official Performance/SEO/Accessibility scores. I measured the underlying vitals directly instead.
5. **Shopify Admin** — cannot verify: collection rules, menu config, the Fera app's configuration, whether policies are set in Settings → Policies, payment providers, or whether express checkout is available but disabled.
6. **Test order** — cannot complete a purchase. **With zero sales, a broken or missing payment method must be ruled out manually.** Please place one real test order end-to-end. No audit from outside can confirm your checkout takes money.
7. **Backlink data** — no Moz/Bing/DataForSEO credentials. Off-page authority unassessed.
8. **DataForSEO** — no credentials. No live SERP positions, search volume, or keyword difficulty.
9. **Tap-target measurement caveat** — I measured 500+ tap targets under 44px on mobile, but this count is inflated by the ~200-country currency dropdown links. I have not separated real navigation targets from that list, so I'm not reporting it as a finding. Worth a manual mobile check.

---

## Cross-references

| Finding | Related |
|---|---|
| Homepage merchandising (confirmed post-JS) | Audit 01 (#1), Audit 02 (#1) |
| Policy corrections | **Supersedes** audit 01 §Priority #2, audit 02 §Tier 1 #1, audit 03 §Issue #5 |
| Fera review correction | **Supersedes** audit 03 §Issue #8 |
| Copied product copy | Audit 03 (#1) |
| Old-domain links | Audit 02 §Root cause 1 — same root cause, more instances |
