# Spirit Seeds — Audit Overview & Synthesis

**Site:** https://spiritseeds.ca · **Date:** 16 July 2026
**Reports:** [01-sxo.md](01-sxo.md) · [02-flow.md](02-flow.md) · [03-content.md](03-content.md) · [04-technical.md](04-technical.md)
**Status:** Audit only — no theme files were modified, nothing was pushed to Shopify.

---

## The one-paragraph answer

**Your site isn't broken. It's unfinished — and it's unfinished in the exact places where a stranger decides whether to trust you with $150.**

I went looking for a technical fault and didn't find one. Your site is fast (measured: main content in 0.6–2.0 seconds, zero layout shift). It's secure. Google can crawl it. Your product schema is better than all three competitors who outrank you. Your photography is complete and excellent. Your story — climbing pines in BC, the pineal gland, seven years at the bench — is genuinely original and is the thing your competitors *can't* copy.

The problem is that **almost none of that is doing any work.** Your homepage sells a hoodie, a chain, and a $5 sticker — not one of your 147 pieces of jewelry. Your 14-day return policy is real and well written and appears nowhere near a buy button. Your product pages describe *stones*, in text copied from a book, instead of describing *the thing you made*. Your review app displays five gold stars with no reviews behind them.

**Nobody is buying because nobody is ever shown anything to buy, and nobody who considers it is given a reason to feel safe.** Both are fixable in days, not months — mostly by moving things you already have.

---

## ⚠️ Read this first: corrections to my own findings

During the technical audit I discovered I'd gotten **two significant things wrong** in earlier reports. I've corrected them inline, but they matter enough to state up front — if you'd read audits 01–03 alone you'd have started with the wrong task.

| I originally said | The truth | Why I was wrong |
|---|---|---|
| **"You have no policy pages — refund, shipping, privacy, terms all 404."** Ranked #1–2 in three reports. | **You have all of them, they're linked in your footer, and they're good.** `/pages/shipping-and-returns` (1,012 words, 14-day returns, full shipping rates, RMA process, contact email), `/pages/terms-and-conditions` (3,019 words), `/pages/privacy-policy` (1,159 words). | I only checked Shopify's *native* URLs (`/policies/refund-policy`). Yours are **custom pages**. The sitemap gave it away. |
| **"No review app is installed."** | **Fera.ai is installed.** But it renders only placeholder skeletons — the ★★★★★ on your homepage are its loading state, not real ratings. | The widget loads via JavaScript; I'd only checked static HTML. |
| **"There's no footer" / "no email published anywhere."** | **Both wrong.** A footer exists (`id="pagefooter"`); an email is published (`spiritseedspinecones@gmail.com`) in the returns policy. | Truncated scan window; email was in a page I'd scored as missing. |

**Net effect: you are in better shape than my first three reports implied.** The trust work is largely *written*. It's just invisible. That's a much cheaper problem.

**Also worth knowing — two of the three "known issues" you handed me were inaccurate:**

| You reported | Actual |
|---|---|
| Homepage `<title>` says "Living Pinecone Jewerly" | ✅ **Confirmed.** Typo + outdated positioning, both real. |
| Homepage has **no** `<h1>` | ❌ It has **two** — the logo wrapper and `<h1>Handmade Forest Jewelry</h1>`. The problem is a *duplicate* H1, not a missing one. |
| Only **8** product links on the homepage | ❌ **Only 3** — and none are jewelry. A hoodie, a chain, and a sticker. Worse than reported. Confirmed with JavaScript executed. |

---

## Scores at a glance

| Measure | Score | What it means |
|---|---|---|
| **SXO Gap** (audit 01) | **34**/100 | How well your site matches what Google rewards for your keywords |
| **Content Quality** (audit 03) | **38**/100 | Originality, depth, structure |
| **E-E-A-T** (audit 03) | **43**/100 | Experience 17/25 · Expertise 8/25 · Authority 5/25 · Trust 13/25 |
| **SEO Health** (audit 04) | **49**/100 | Technical compliance |
| **AI Citation Readiness** (audit 03) | **24**/100 | Likelihood of being cited by ChatGPT/Perplexity/AI Overviews |
| **Core Web Vitals** (audit 04) | ✅ **PASS** | LCP 0.6–2.0s, CLS 0 — **all pages, both devices** |

---

## Top 10 issues, ranked by likely impact on sales

### 1. 🔴 Your homepage sells a sticker, not jewelry
**Found in:** 01 (#1), 02 (#1), 04 (O-7) — *the only finding all four audits independently ranked first*

Your homepage links to exactly **3 products**: `bamboo-hoodie-spirit-squirrel`, `custom-made-gold-chain`, `spirit-seeds-sticker-special`. **Zero of your 147 pendants and earrings.** Confirmed with JavaScript fully executed — it's not a rendering artifact.

Your competitors: **Third Eye Pinecones shows 28 products** on their homepage. Little Sycamore, 20. Aura Pinecones, 5.

**Why it's #1:** everything else on this list is a *conversion* problem. This one is an *exposure* problem — it comes first in the funnel, so it caps the impact of every other fix. A visitor who never sees a pendant cannot be persuaded by better copy about pendants.

**Fix:** featured-product grid, 12–24 pieces, above the fold. *Low effort.*

---

### 2. 🔴 Your product pages describe stones, in text copied from a book
**Found in:** 03 (#1)

Your product copy is near-verbatim from **Judy Hall's *The Crystal Bible*** — reproduced across dozens of crystal shops (verified: crystalvaults.com, kernowcraft.com, tinyrituals.co, ravencrystals.com). Three problems at once: **zero SEO value** (Google's seen it on 100 domains), **it never describes your product** (no size, metal, chain, pinecone species, weight — on any of 150 products), and **it's copyrighted text**.

Compounding it: only **97 distinct descriptions across 150 products**; **28 duplicate titles** covering 76 products (ten are just "Labradorite"); **29 URLs contain the word "copy"**.

**The sharpest example:** `/products/tigers-eye` is **$122**. `/products/larimar-spirit-seed-copy-1` is titled "Tigers Eye - Spirit Seed", costs **$250**, carries the **identical description**, and lives at a URL that says *larimar*. A comparison shopper finds both and concludes your pricing is arbitrary.

**Fix:** rewrite descriptions to describe the actual object. Start with the 20 pieces over $200. *Medium effort, highest strategic return.*

---

### 3. 🟠 Your trust story is written, real, and invisible
**Found in:** 02 (root cause 3, revised), 04 (Correction 1) — *revised down from Critical*

You have a **14-day return and exchange policy**, a **lifetime warranty**, a **working repair process**, a full shipping rate table, and a 3,019-word terms page. **None of it appears on a product page or in the cart.** And Shopify's checkout auto-links `/policies/*` — which are **empty** — so **checkout displays no policy links at all**.

Meanwhile Third Eye Pinecones puts *"Free Shipping Worldwide"* **in their title tag** — answering the #1 shopper anxiety before the click. Your shipping is $10 domestic / $40 international, disclosed only in a footer page.

**Fix:** a one-line trust block on every PDP — *"14-day returns · Lifetime warranty · Ships from BC in 2 business days"* — plus paste your existing text into Settings → Policies. **Zero new writing.** *Low effort, high return.*

---

### 4. 🟠 Your best asset is on the pages nobody visits
**Found in:** 03 (#2), 01 (personas)

`/pages/pinecone-symbolism` (908 words), `/pages/the-handmade-process` (576), `/pages/story` (424), `/pages/makers` (260 — *"My name is Tristan… making these little wonders for the last 7 years"*). This is original, first-hand, specific — exactly what Google's guidelines reward and what competitors cannot fake.

**Not one product page links to any of it.**

Aura Pinecones outranks you partly on one word: **"Knobcone"** — naming their pinecone species. You have a better story and it's three clicks from the buy button.

**Fix:** a short provenance block + link on every PDP. You've already written it. *Low effort.*

---

### 5. 🟠 Your review app shows five gold stars and zero reviews
**Found in:** 04 (S-3), 03 (#3, corrected)

Fera.ai renders **77 elements whose CSS classes contain the word `placeholder`** on your homepage (`fera-storeRating-widget-placeholder`, `fera-placeholder fera-stars`). The ★★★★★ a visitor sees is **skeleton loading state**. On product pages Fera renders **nothing** — no reviews, no rating, no "write a review".

For a brand whose entire pitch is authenticity, displaying fake-looking stars is worse than displaying none. You're also paying two third-party connections for a feature that shows nothing.

**Fix:** configure it or remove it. *Low effort.*

---

### 6. 🟠 You walked away from the one search term you could win
**Found in:** 01 (#3, §2)

**"Pinecone jewelry"** = a small, winnable SERP — 4–5 independent makers, and you have **146 pinecone products**, more than any of them.
**"Forest jewelry"** = **8 of the top 10 results are brands with "Forest" in their name** (Silver Forest, Forest Fancy, Lost Forest, Forest Fancies, forest-jewels). Google reads it as a *brand* query. You cannot win it.

You repositioned from the pond you could be biggest fish in, to an ocean — and did it **halfway**: `<title>` says "Pinecone", `<h1>` says "Forest", schema says "SpiritSeed Pinecones", biggest collection is `/collections/pinecone-jewelry`. Google resolves the ambiguity by ranking you for neither.

**The resolution: "pinecone" is the search term. "forest" is the brand story.** They're different jobs. Keep the forest poetry in your copy; let the title tag say what you sell.

**Fix:** `Handmade Pinecone & Crystal Jewelry | Spirit Seeds`. *Trivial effort.*

---

### 7. 🟠 Google can't see a single one of your ~900 photographs
**Found in:** 03 (#7), 04 (Images)

**62 of 63** homepage images and **58 of 59** product images have **empty alt text**. The only non-empty alt on the entire site is the logo — `alt="Spirit Seeds "`, with a trailing space.

Jewelry is bought with the eyes and Google Images is a major channel for it. 150 products × ~6 images = ~900 photos, all invisible. Your images are otherwise *excellently* optimized (WebP/AVIF, lazy-loaded, zero layout shift).

**Fix:** descriptive alt text. *Medium effort, opens a free channel.*

---

### 8. 🟠 Menus that promise things that aren't there
**Found in:** 02 (#2, #3, #4)

- **"Accessories"** (main nav) → **0 products**, and no "nothing here" message. Just a heading and white space.
- **"Feather Earrings"** → **0 products**, same.
- **"Tear Drop"** (under Earrings) → 52 products of types `Pendant, Chain, Earring, Gift Cards, Hoodie`. Someone shopping for tear-drop earrings gets a **hoodie**. Your real Earrings collection has **4** products.
- **Footer "Gift Cards"** → an **Under Construction** page — while a real **$50 gift card** sits live at `/products/spirit-seed-gift-card`. Free revenue, severed.
- **"Crystal Meanings"** → Under Construction.

Because your homepage shows no products, **100% of browsing depends on this menu** — and it's the least reliable thing on the site.

**Fix:** hide the empty collections, repoint Gift Cards, fix the tear-drop rules. *Trivial-to-low effort.*

---

### 9. 🟡 The rebrand was never finished, and it shows everywhere
**Found in:** 02 (root cause 1), 04 (T-4, T-5, T-12)

One root cause, many symptoms:
- Footer policy links hard-coded to **`spiritseedpinecones.com`** (retired domain) — a redirect hop on every click
- Privacy Policy cites **`www.spirit-seeds.com`** — a **third** domain that **doesn't resolve at all**
- Footer: *"Copyright Spirit Seeds Pinecones **2023**"*
- Schema brand: `"SpiritSeed Pinecones"`; seller: `"Spirit Seeds "` — **four brand-name variants** across the site
- Contact email: `spiritseedspinecones@gmail.com` — Gmail + retired brand
- **Location contradiction:** footer says **"Okanagan, BC"**; shipping policy says **"our Vancouver studio"** (~400 km apart)
- `/pages/under-construction` still wired into two menus

**Fix:** one deliberate pass over menus, footer, and schema. *Low effort, closes ~7 findings.*

---

### 10. 🟡 Typos and junk pages, quietly taxing a premium price
**Found in:** 03 (#11, #14), 04 (T-1, T-2, T-3)

**Typos:** `<title>` **"Jewerly"** (also in homepage *body copy* and on `/pages/the-handmade-process`) · **"Reconnect with natures Harmoney"** — sitewide announcement bar, every page · **"Skillfuly"**, **"realxed"**, **"positive affect"** (`/pages/makers`) · **"How to I get a repair Started?"** · **"Earings"**, **"Made it Order"** (menus) · **"Over 10 years"** vs **"the last 7 years"** — contradicting itself on one page.

**Junk in your sitemap** — 4 of 14 submitted pages: `/pages/under-construction`, `/pages/about` (**completely empty**), `/pages/amethyst` (**completely empty**), `/pages/repairs` (word-for-word duplicate of `/pages/repairs-and-warranty`). You're telling Google to index your under-construction page and two blank pages.

**Fix:** proofread; delete/redirect the four pages. *Trivial effort.*

---

## What's genuinely good (don't let anyone "fix" these)

| Asset | Evidence |
|---|---|
| **Speed** | LCP 0.6–2.0s, **CLS exactly 0** on every page, both devices. Rare and excellent. Speed is *not* your problem. |
| **Product schema** | Valid `Product` + `BreadcrumbList` with SKU, price, currency, availability — **better than all three competitors**, none of whom emit any. |
| **Photography** | 150/150 products, ~6 images each, WebP/AVIF, lazy-loaded. Zero gaps. |
| **The story** | Original, first-hand, specific. The one thing competitors cannot copy. |
| **The policies** | 14-day returns, lifetime warranty, full shipping table, working repair form. Most small Shopify stores don't have this. |
| **Security & crawlability** | HTTPS, HSTS, CSP, all domains consolidated, canonicals correct, robots.txt sane. |
| **Agentic commerce** | `llms.txt`, `agents.md`, UCP/MCP endpoint all live — AI shopping agents can already transact with you. |
| **The voice** | Distinctive, un-generic, human. Reads as nothing like AI slop — worth more every year. |

---

## Suggested order of attack

Roughly by return-per-hour. **Everything in week 1 is low-effort and uses material you already have.**

### Week 1 — "make the store visible and safe" (est. 1 day total)
1. Featured-jewelry grid on the homepage *(issue #1 — do this first)*
2. Fix the title tag: "Jewerly" → `Handmade Pinecone & Crystal Jewelry | Spirit Seeds` *(#6, #10)*
3. Fix "Reconnect with natures Harmoney" — it's on every page *(#10)*
4. Trust block on every PDP: *"14-day returns · Lifetime warranty · Ships from BC in 2 business days"* *(#3)*
5. Paste policy text into Settings → Policies so **checkout** links it *(#3)*
6. Hide the 2 empty collections; repoint footer **Gift Cards** → the real gift card *(#8)*
7. Fix or remove Fera *(#5)*
8. Delete/redirect the 4 junk pages *(#10)*

### Week 2 — "make it findable and credible"
9. Alt text across product images *(#7)*
10. Provenance block + story link on every PDP *(#4)*
11. `Organization` + `WebSite` schema on the homepage (currently zero) 
12. Fix the duplicate H1; add H1s to the 4 pages missing one
13. One rebrand pass: old-domain links, dead domain in privacy policy, 2023 copyright, brand-name variants, Okanagan-vs-Vancouver *(#9)*
14. Fix the Tiger's Eye duplicate ($122 vs $250) and audit the other 28 "copy" URLs *(#2)*

### Weeks 3–4 — "make it worth buying"
15. Rewrite product descriptions — top 20 pieces over $200 first *(#2)*
16. Differentiate the 28 duplicate titles (10× "Labradorite") *(#2)*
17. Enable express checkout (Shop Pay / Apple Pay)
18. Add "Only one available — one of a kind" to PDPs — every product has exactly 1 variant; it's true, free, and on-brand
19. Build a real FAQ page + FAQ schema (`/pages/shipping-and-returns` is *already* in Q&A format)
20. `aggregateRating` schema once real reviews exist

---

## ⚠️ Before you do any of this — three things only you can check

**These are the highest-value actions in this entire document, and I couldn't do any of them from outside.**

### 1. Place a real test order. Today.
You have **zero sales**. Every audit here assumes people arrive, browse, and lose confidence. **There is a simpler possibility I could not rule out: your checkout may not work.** I verified the Add to Cart button is a clean, standard, unbroken form — I could not verify that money actually arrives. I also found **no express checkout buttons** (no Shop Pay / Apple Pay / PayPal), which sometimes indicates payment configuration issues.

**Buy something from your own store with a real card.** If that fails, nothing else on this list matters.

### 2. Connect Google Search Console + GA4.
The central question — **"does nobody visit, or do people visit and not buy?"** — cannot be answered without them. Every priority above assumes the second. **If it's the first (you're not indexed, or you have no traffic at all), the order changes completely** and issues #6 and #7 jump to the top. This is a 10-minute setup that would sharpen everything here.

### 3. Check whether you have permission to use *The Crystal Bible* text.
If you licensed it, finding #2's copyright angle is void (the duplicate-content and "doesn't describe the product" problems remain). If you didn't, rewrite regardless of SEO.

---

## Everything else I couldn't check

| Skipped | Why | Impact on this audit |
|---|---|---|
| Google Search Console | No access | Cannot confirm indexation status |
| Google Analytics 4 | No access | Cannot locate the actual drop-off point |
| CrUX field data | No API key | CWV are lab numbers (fast connection) — optimistic, but the margin is large |
| Lighthouse | Not installed | Measured raw vitals with Playwright instead |
| DataForSEO | No credentials | No search volume, SERP positions, or keyword difficulty. The pinecone-vs-forest call rests on SERP *composition*, not volume |
| Backlink data (Moz/Bing) | No credentials | Off-page authority unassessed |
| Shopify Admin | Auth required | Cannot verify collection rules, Fera config, payment settings, draft products |
| Test purchase | No payment credentials | **Cannot confirm checkout works — see above** |
| Real mobile device | Emulation only | Tap targets measured but inflated by the currency dropdown; not reported as a finding |

**One methodological note:** the WebSearch results are US-localized; you're a Canadian store, so your real SERPs may differ.

---

## The bottom line

You have been treating this as *"my site must be broken somehow."* It isn't. You have a fast, secure, well-photographed store with a genuinely original story, a real warranty, and better structured data than the competitors outranking you.

What you have is a store that **never shows anyone the jewelry**, and **never tells anyone it's safe to buy** — while the words that would do both are already written, sitting one page away.

That's not a rebuild. That's a week of moving things.

---

*Audits performed 16 July 2026. No theme files modified; nothing pushed to Shopify. Corrections to audits 01–03 are marked inline in each and summarized above.*
