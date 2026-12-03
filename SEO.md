# SEO — research, architecture and plan

Living document. Updated when tactics change, not on every commit.

---

## 1. What we found when we looked at the actual SERPs

Queries tested live on DuckDuckGo and Bing (Dec 2026):

### `tneb bill calculator` — the money SERP

| # | Result | What they do well | Where they are weak |
|---|--------|-------------------|---------------------|
| 1 | **calculatortrends.com/tneb-electricity-bill/** | Big interactive calculator, tariff-type selector, worked example, 3-question FAQ, internal link to a slab guide | **Outdated tariff** — still prices 100 free units and ₹2.35 for 101–200, i.e. the pre-May-2026 scheme, while claiming "2026". Generic multi-niche site, no TN specificity |
| 2 | **inbillcalculator.com/tneb-bill-calculator** | Exact-match page title, "2026" in title | Thin tool page |
| 3 | **tncurrentbill.in** | Pure TN focus, budget/reverse calculator ("stay within a budget"), plain-language copy, guides section (name transfer, solar/net metering), Tamil language toggle | No visible source citations; slab table only, no worked receipts |
| 4 | **tnebnet.org/awp/tariffMaster** | The *official* TANGEDCO calculator — highest authority by far | Hostile UX, no explanation of the maths |
| 5 | **electricbill.in**, **billcalc.in**, **desicalculator.com**, **electricitybillcalculator.in**, **tnebbillcalculator.info** | Volume plays — billcalc.in alone links calculators for ~50 states + water + gas from its nav | Boilerplate prose, little tariff-specific writing |

**Conclusions:**

1. **No competitor combines (a) verified 2026 rates with (b) genuine explanatory prose.** Most rank on exact-match URLs and are stale or thin. That is our wedge: every page is priced from current TNERC orders, cites them, and explains the maths.
2. **Reverse/budget calculation is a real feature gap** — tncurrentbill.in's "stay within a budget" is the only one offering it. → built this cycle on `/tneb-bill-calculator` (budget → max units table).
3. **Scale is the incumbents' moat** (billcalc.in links 50+ states from every page). Our answer: same discipline at Phase-2 fan-out (BESCOM next), dense internal links now.
4. **Official tnebnet.org ranks for the head term.** We cannot out-authority it — we out-explain it and link to it (already done: tariff schedules, bill status, payment portals).

### What Google shows that is *not* the calculators

For `"tneb bill calculator"` with quotes, Bing returned only official TANGEDCO/TNEB portals. Implication: the **informational and transactional intents are split** — official portals own "pay/check bill", calculator sites own "estimate". Our pages must never blur the two (hence the repeated "official bill is the final record" disclaimer, which also protects AdSense compliance).

---

## 2. Keyword → page map

One page owns each keyword. No two pages target the same head term (avoids cannibalisation).

### Phase 1 — TNEB (shipped)

| Keyword | Target page | Title/H1 status |
|---|---|---|
| `tneb bill calculator` | `/tneb-bill-calculator` | ✅ in title + H1 |
| `tneb bill calculator 2026` | `/tneb-bill-calculator` | ✅ title has (2026) |
| `tneb bill calculator for residential` | `/tneb-bill-calculator` ("Residential vs commercial" H2 + FAQ) | ✅ new this cycle |
| `tneb bill calculator for commercial` | `/tneb-bill-calculator/commercial` | ✅ in title |
| `tneb bill calculator old vs new` | `/tneb-tariff-old-vs-new` | ✅ in title + H1 |
| `electricity bill unit rate calculator` | `/tneb-slab-rates` + 20 per-unit pages | ✅ "unit rate" in copy; homepage keywords |
| `tamil nadu tneb bill calculator`, `tneb current bill calculator` | `/tamil-nadu` hub | ✅ added to hub keywords |
| `tneb bill calculator online` / `new` / `old` / `house` | covered by money page FAQ ("old or new" question) + units pages | ✅ |
| `tneb bill 500 units` etc. | `/tneb-bill-calculator/{units}` — 20 pages, each with engine-computed H1 ("TNEB Bill for 500 Units — ₹1,570.00") | ✅ |
| `tneb bill calculator app` | money-page FAQ ("Is there a TNEB bill calculator app?") — we answer honestly instead of pretending to ship an app | ✅ |
| `tneb bill calculator 2026 pdf` / `for commercial pdf` | **not chased yet.** Honest version: `/tneb-slab-rates` is print/PDF-friendly (Ctrl+P renders the chart cleanly). A real PDF download is a Phase-2 task — see "Open content gaps" |
| `tneb solar bill calculator` (+ `in tamilnadu`) | **Open content gap.** We do not model net metering and will not fake it. Plan: a blog guide on TN rooftop-solar net metering billing (no calculator claim) once sources are gathered |

### Phase 2 — BESCOM (prepared, not built)

| Keyword | Planned target | Notes from SERP |
|---|---|---|
| `bescom bill calculator` | `/bescom-bill-calculator` | Same template as TNEB money page |
| `electricity bill calculator karnataka` | `/karnataka` hub | Hub links per-unit pages + guides |
| `bescom unit charges for house`, `bescom bill calculation formula` | `/bescom-slab-rates` | Formula section = worked example, like TNEB |
| `1 unit electricity cost in bangalore 2026`, `200 units of electricity cost in bangalore` | per-unit pages `/bescom-bill-calculator/{units}` | "1 unit cost" intent = marginal rate → first H2 must answer ₹/unit directly |
| `bescom new meter connection charges calculator` | **Open content gap** — new-connection charges are a separate published tariff; needs its own researched page, not a calculator guess |
| `how to check if bescom bill is paid` / `how to check bescom bill` | `/bescom-bill-status` (HowTo, mirrors TNEB bill status page) | Transactional-intent page with official portal links |
| `bescom water bill calculator` | **Out of scope** (BWSSB, different utility). Do not squat the keyword with a fake page |
| `what is bescom bill` | intro section on the hub or a blog post | Informational long-tail |

Rule of thumb used above: **one intent, one page**; if we cannot serve the intent honestly (solar, water, connection charges), we log it as a gap instead of shipping filler.

---

## 3. On-page — what is implemented (and verified in build output)

- **One `<h1>` per page** — asserted across all 15 route types by fetching each and counting `<h1>` (see §5). The money page has exactly one; "TNEB Bill Calculator" also appears in `<title>`, `og:title`, meta keywords and JSON-LD — that is normal repetition, not multiple H1s.
- Unique `<title>`/meta description per page; units pages compute both from the engine.
- FAQ blocks with `FAQPage` JSON-LD on: money page, commercial, slab rates, old-vs-new, bill status, **state hub**, and **all 20 units pages** (computed per page — no two share an answer).
- `BreadcrumbList` JSON-LD on every content page; `WebApplication`, `Dataset`, `HowTo`, `Article`, `BlogPosting`, `CollectionPage` where they genuinely apply.
- Canonical URLs everywhere; `robots` meta; 404 page noindexed.
- Semantic HTML: single H1 → H2 sections → H3; tables with `<caption>`/`<th scope>`; `<time>` elements; skip link.
- Self-hosted fonts, static HTML for every money page (content is in the served HTML, not injected client-side).

### Is FAQ important for ranking? (asked directly)

Yes, but not for the reason people quote:

- **FAQ rich results are essentially dead for normal sites** — Google now shows `FAQPage` rich results only for well-known government and health sites. Do not expect blue FAQ links in the SERP because of this markup.
- **Where FAQ actually helps:** (1) it matches long-tail and People-Also-Ask phrasing that shares nothing with your H1; (2) it keeps a searcher on the page instead of bouncing back to the SERP (pogo-sticking is a real engagement signal); (3) each question is a natural internal-link anchor (ours link to the slab chart, bill-status guide, old-vs-new page); (4) it forces us to answer objections — app, solar, monthly-vs-bi-monthly — that a thin tool page never would.
- **Our rule:** every FAQ entry must carry a specific number, order reference or link. No "electricity bills can be confusing!" filler — the CI duplicate-prose and placeholder gates exist for exactly this.

---

## 4. Internal linking architecture

```
                    /  (homepage)
                     ├── /tamil-nadu  (state hub)
                     │     ├── /tneb-bill-calculator ── /tneb-bill-calculator/{100..2000}
                     │     │        ├── /tneb-bill-calculator/commercial
                     │     │        ├── /tneb-slab-rates
                     │     │        └── /tneb-tariff-old-vs-new
                     │     ├── /tneb-bill-status
                     │     └── /blog/*  (5 articles, cross-linked by topic)
                     └── /blog ─ /blog/{slug} ─ /blog/tags/{tag}
```

- **Hub ↔ spoke:** hub links every page; every units page links hub + calculator + slab rates + old-vs-new + a relevant article.
- **Related-pages module** (`RelatedLinks`) on slab rates, old-vs-new, commercial, bill status — four context-specific links each, not generic "you may also like".
- **Blog cluster:** each article ends with tag chips + three related articles chosen by shared tag (`relatedPosts()`), so a 5-post blog already forms a crawlable cluster that grows automatically with Phase-2 posts.
- **Units chain:** prev/next 100-unit links (`100 → 200 → … → 2000`) give Google a deterministic crawl path through all 20 pages.
- **Sitemap** is generated from real route data only — no URL is advertised that does not build.

---

## 5. Practical verification performed this cycle

| Test | Method | Result |
|---|---|---|
| H1 count per page | HTTP GET each of the 15 route types, regex `<h1` | **exactly 1 everywhere** |
| Title/OG/H1 sanity | parsed `<title>`, `og:title`, H1 from served HTML | unique, keyword-front-loaded |
| FAQ JSON-LD present | parsed `application/ld+json` blocks | FAQPage on all FAQ pages |
| Internal link audit | extracted every `href="/…"` from `src/`, matched against built routes | 0 broken links |
| SERP competitor check | DuckDuckGo/Bing live queries (see §1) | 8 competitor pages fetched and compared |
| Word depth per page | served HTML → strip `<script>` → strip tags → count | money page ~2.7k words, commercial ~1.4k, slab rates ~1.4k, old-vs-new ~1.3k, bill status ~1.1k, hub ~0.9k, each units page ~1.2k ×20 (intro + context + computed tables + 3 FAQs), each article ~1.1k |

---

## 6. Off-page plan (Phase 2 — human execution required)

We cannot build backlinks from code; these are actions for the site owner. In rough priority order:

1. **Google Search Console** — verify domain, submit `sitemap.xml`, inspect the money page, request indexing. Also Bing Webmaster Tools + IndexNow (Bing covers DuckDuckGo). This is the single highest-ROI off-page step and takes 20 minutes.
2. **Fix what GSC reports** — after 2–4 weeks, look at queries with impressions but no clicks; rewrite titles for those pages (title matching is the cheapest ranking lever).
3. **Answer-engine presence** — Reddit/Quora answers to "TNEB bill 500 units cost" type questions, with a genuine walkthrough and *then* the link. These threads themselves rank.
4. **Local/community directories** — justdiam/India-listing style directories are low value; skip anything that is a link farm. One real listing on a trusted `.in` directory > 100 spam links.
5. **Data-page outreach** — the slab-rate chart is genuinely useful; pitch it as a reference to Tamil Nadu consumer forums and personal-finance bloggers who already write about electricity bill hikes.
6. **Digital PR hooks** we can honestly own: "₹478 for one unit: the 500-unit cliff calculator" (near G.O. No. 50 anniversary dates), "old vs new: what the 200-free-units order is worth per household" — data-driven, not opinion.
7. **Never**: bought links, PBNs, keyword-stuffed press releases, auto-generated article directories. AdSense and Google spam policies overlap here; one bad link campaign can sink the domain before it starts.

**KPIs to track monthly:** indexed pages (GSC), money-page average position for "tneb bill calculator", clicks per indexed page, and which units pages get impressions (tells us where to expand to 250/350-unit steps later).

---

## 7. Open content gaps (do not fill with filler)

| Gap | Why we have not shipped it | Plan |
|---|---|---|
| Solar / net-metering billing (TN) | Exported-energy rules are a different tariff; guessing = wrong money | Blog guide with cited TNERC net-metering regulations; no calculator until modelled |
| `… calculator pdf` | No honest PDF exists yet | Print styles on `/tneb-slab-rates` + optional generated PDF in Phase 2 |
| New-connection charges (BESCOM/TNEB) | Separate published charge schedules | Research page per state in Phase 2, `status: 'draft'` until verified |
| Monthly billing toggle | TN domestic is bi-monthly by law; a toggle would show wrong numbers | Answered in FAQ instead |
| Tamil language UI | Big lift (translation + review) | Phase 3 candidate — competitor tncurrentbill.in already offers it |
| Tag archives indexability | With 5 posts, tag pages are thin | Currently `noindex,follow`; flip after 20+ posts (see `blog/tags/[tag]` metadata comment) |

---

## 8. Keyphrase rules — enforced, not aspirational

`npm run audit:seo` reads the **prerendered HTML** in `.next/server/app` (what
Googlebot actually sees) and asserts, per page:

| # | Rule | Why |
|---|------|-----|
| 1 | SEO title (brand suffix excluded) is 25–60 chars and contains every keyphrase word | Truncation kills the click; the phrase must be in the tag |
| 2 | Meta description is 110–160 chars and contains the keyphrase or a synonym | Snippet budget + relevance |
| 3 | Exactly one `<h1>`, and it contains the keyphrase | Heading hierarchy is a relevance signal |
| 4 | Every keyphrase word appears across the `<h2>`s (cumulative coverage) | Subheadings are where Google looks for topic coverage |
| 5 | ≥2 `<h2>`/`<h3>` headings carry a listed synonym | Stops the page reading like keyword repetition |
| 6 | Keyphrase appears in the visible body text | Basic relevance |
| 7 | If `<h3>`s exist, ≥1 carries the keyphrase or a synonym | Same, one level down |
| 8 | Canonical + viewport present on every page | Index hygiene / mobile-first |

Notes on how it is tuned (not gamed):

- Word matching is **order-free and fuzzy**: `1,000 units` matches `1000`,
  `slab-by-slab` matches `slab`. Function words (`the, of, vs, …`) are exempt —
  demanding the literal word `vs` in a heading would be nonsense.
- Coverage rule (4) is cumulative across headings, not "the whole phrase in
  one H2" — a 5-word keyphrase would be unreadable stuffed into one line.
- Snippet budgets apply only to pages with a keyphrase target; `/privacy` etc.
  are not search targets and are checked for structure alone.
- Blog posts whose editorial `title` exceeds 60 chars declare a shorter
  `seoTitle` in frontmatter; the H1 keeps the full title.

Two more probes (both need a running server, default `http://localhost:3001`):

- `npm run audit:mobile` — headless Chrome at 360×740: viewport meta, no
  page-level horizontal overflow (tables may scroll inside their own
  container), tap targets ≥24×24 (inline-in-text links exempt, per Google's
  own guidance), body text ≥14px. **10/10 routes pass.**
- Lighthouse (mobile emulation, system Chrome): on `/tneb-bill-calculator` —
  FCP 1.9s, LCP 4.0s, speed index 2.3s, TBT 174ms, CLS 0, **zero failing
  binary audits**, `meta-description`, `document-title`, `canonical`,
  `robots-txt`, `link-text`, `crawlable-anchors`, `font-size`, `tap-targets`
  and `heading-order` all score 1. (Local numbers; production will differ by
  host.)

### What this pass actually changed

99 → 0 audit failures, via real content work: keyphrase-bearing titles/H1s on
the hub, blog index, old-vs-new and homepage; descriptions trimmed to the
snippet budget on 12 pages; H2s rewritten to carry keyphrase + synonyms
(`TNEB domestic LT-IA slabs…`, `Old scheme vs new scheme: what TNEB changed`,
`…at the 500-unit boundary`, etc.); a missing H1-level keyphrase on
`/tamil-nadu` fixed; units-page H2s made consumption-specific
(`500 units on your TNEB bill: where they land`); heading-order fixed on both
calculator pages by giving the calculator its own H2 (was H1 → H3 skip); and
one real mobile bug — units pages scrolled horizontally at 360px because the
table's grid item lacked `min-w-0`.
