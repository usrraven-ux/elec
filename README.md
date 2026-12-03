# ElectricityBillCalc — India State-wise Electricity Bill Calculators

Production-ready, AdSense-ready, SEO-first static site built with **Next.js 16
(App Router, Cache Components)**, TypeScript and Tailwind CSS v4. Every tariff
number is traced to a published regulator order; every page is statically
generated at build time.

> **Phase 1 status:** the Tamil Nadu (TNEB/TNPDCL) vertical is complete
> end-to-end — domestic + commercial calculators, 20 per-unit pages, slab
> charts, guides, blog pipeline and full site plumbing. The remaining 7
> Phase-1 states fan out from this template.

## Quick start

```bash
npm install
npm run dev        # http://localhost:3000 (generates public/ads.txt first)
npm run verify     # content gate → lint → tests → production build
```

Individual commands:

| Command | What it does |
| --- | --- |
| `npm run dev` | Dev server (runs `scripts/generate-ads-txt.mjs` first) |
| `npm run build` | Production build — **runs the content gate first** (`prebuild`) |
| `npm run check:content` | CI content gate (see below) |
| `npm test` | Vitest — engine golden tests + tariff registry invariants |
| `npm run lint` | ESLint |
| `npm run verify` | Everything CI runs, in order |

## Environment variables

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_SITE_URL` | Production | `https://electricitybillcalc.com` | Absolute URL base for canonicals, sitemap, robots and JSON-LD. It is read at build time by `src/lib/site.ts`, the single file that owns the site URL. |
| `NEXT_PUBLIC_ADSENSE_CA_PUB` | After AdSense approval | *(unset)* | Your `ca-pub-…` publisher ID. When set, `public/ads.txt` is generated with the AdSense authorisation line and `AdSlot` components begin rendering. When unset, the site runs ad-free with no layout shift later. |

Copy `.env.example` to `.env.local` for local overrides.

## Architecture

```
src/
  app/                      # App Router pages — all statically generated
    tneb-bill-calculator/   # money page + [units] ×20 + commercial
    tneb-slab-rates/        # complete slab chart (Dataset JSON-LD)
    tneb-tariff-old-vs-new/ # 100 → 200 free units comparison
    tneb-bill-status/       # official portal guide (HowTo JSON-LD)
    tamil-nadu/             # state hub (CollectionPage JSON-LD)
    blog/                   # MDX index + [slug]
    about|contact|privacy|terms|disclaimer/
    sitemap.ts  robots.ts  not-found.tsx
  components/               # header/footer, AdSlot, receipt, slab table, calculator
  content/blog/*.mdx        # articles with required frontmatter
  data/
    tariffs/                # ONE TYPED FILE per DISCOM/category/fiscal year
    units-notes.ts          # hand-written prose for every units page
  lib/
    tariff/engine.ts        # pure-TS calculation engine (no API, no backend)
    tariff/registry.test.ts # drafts can never enter the registry
    blog.ts                 # MDX frontmatter loader
    site.ts  format.ts
scripts/
  check-content.mjs         # CI content gate
  generate-ads-txt.mjs      # ads.txt from the AdSense env var
```

**Design system:** warm off-white `#FAFAF7` / dark `#0F1115`, deep indigo
`#1E3A5F` accent, teal `#0E7C66` for subsidy/free, receipt-style slab
breakdown, serif article body, tabular numerals, class-based dark mode with a
no-flash inline script. Self-hosted fonts via `next/font/google` (Inter,
Source Serif 4, IBM Plex Mono).

## How tariff data works (the trust model)

1. **One typed file per tariff** in `src/data/tariffs/{state}/` — slabs,
   subsidy tiers, fixed charges, duty, sources. No API, no database, no
   placeholder numbers.
2. **`status: 'verified' | 'draft'`.** Pages call `requireVerified()` which
   throws on drafts, and `scripts/` + `registry.test.ts` guarantee a draft
   never enters the registry — so an unverified number cannot render.
3. **`verifiedOn` dates go stale or the build fails.** `check-content.mjs`
   compares every `verifiedOn` against `TARIFF_MAX_AGE_DAYS` (100 days) in
   `src/lib/site.ts`. Re-verify against the source order, update the date,
   ship.
4. **Golden tests lock published rupee figures.** `engine.test.ts` asserts
   ₹1,570.00 (500 units), ₹2,048.40 (cliff), ₹6,870.00 (1000 units), etc. A
   regression cannot quietly ship wrong money.

### Updating a tariff

1. Read the new TNERC/SERC order (linked inside each tariff file).
2. Edit the tariff file; set `verifiedOn` to today; keep `status: 'verified'`
   only if every figure was checked against the order.
3. Update any affected prose figures (the golden tests will tell you which
   totals are quoted in copy).
4. `npm run verify`.

## Content gate (`npm run check:content`)

Runs automatically before every build and in CI (`.github/workflows/ci.yml`):

- **No placeholders** — fails on `TODO`/`FIXME`/`XXX`/`HACK`, “coming soon”
  or lorem ipsum anywhere in `src/` or `scripts/`.
- **No duplicate prose** — hashes every prose block >80 chars across
  `src/content/**` and `src/data/units-notes.ts`; identical text in two places
  fails (blocks template-swapped paragraphs).
- **No stale tariffs** — every `verifiedOn` within `TARIFF_MAX_AGE_DAYS` and
  never in the future; every tariff file must carry a `status` field.
- **MDX frontmatter** — `title`, `description`, `date` (YYYY-MM-DD),
  `reviewedBy`, `tags` required on every article.

## AdSense compliance package

- `About`, `Contact` (with email), `Privacy`, `Terms`, `Disclaimer` pages —
  linked in the footer.
- `public/ads.txt` — generated from `NEXT_PUBLIC_ADSENSE_CA_PUB`; never
  hand-edited.
- Ads render only after the publisher ID is configured (`AdSlot` renders
  nothing → no later layout shift); ad slots are clearly separated from
  tariff content.
- No accounts, no collection of consumer numbers — calculations run entirely
  client-side (stated in Privacy and on every calculator page).

## Technical SEO checklist (implemented)

- [x] Static generation for every content route (45 routes; verified in
      `prerender-manifest.json`)
- [x] Canonical URLs + `alternates` on every page
- [x] `sitemap.xml` generated from actual route data (units + posts) — never
      advertises a missing URL
- [x] `robots.txt` with sitemap pointer
- [x] JSON-LD: WebSite, WebApplication ×2, Dataset, HowTo, Blog, BlogPosting,
      Article, CollectionPage, BreadcrumbList, FAQPage
- [x] Per-page unique titles/descriptions (units pages compute them from the
      engine)
- [x] 404 page (noindex) + working `notFound()` for unlisted unit values
- [x] Internal linking: hub ↔ units ↔ guides ↔ blog, breadcrumb trails
- [x] Mobile-first responsive layout, semantic HTML, skip link
- [x] Self-hosted fonts (no render-blocking third-party requests)

## [HUMAN TASKS] — before launch

These cannot be done by the agent and must be completed by the site owner:

1. **Tariff data sign-off.** Every number was researched from official
   TNERC/TNPDCL orders (order numbers and URLs are inside each tariff file),
   but a human should spot-check the four TN tariff files against the linked
   PDFs before launch, then confirm `verifiedOn: '2026-12-01'`.
2. **Editorial review.** Read through all pages and the 5 seed blog articles
   in `src/content/blog/` — the `reviewedBy` field currently reads
   “ElectricityBillCalc Editorial Desk”; replace with a real reviewer name if
   preferred, and edit any prose you want in your own voice.
3. **AdSense application.** Apply at adsense.google.com with the domain, then
   set `NEXT_PUBLIC_ADSENSE_CA_PUB` in the deployment environment. The site
   complies with program policies (original content, privacy policy, clear
   navigation, no misleading “government site” claims) but approval is
   Google's decision.
4. **Domain + DNS.** Point `electricitybillcalc.com` at the host and submit
   the sitemap in Google Search Console.
5. **Contact email.** `support@electricitybillcalc.com` in `src/lib/site.ts` must be an
   inbox you actually read (AdSense reviewers may test it).

## Phase 1 roadmap (after the human tasks)

- Fan the template out to the 7 remaining states: one tariff directory each
  (`status: 'draft'` while researching → flip to `'verified'` when sourced),
  a hub page, and per-state guides — the registry test and content gate
  enforce quality automatically.
- Grow the blog from the 5 seed articles to 20+ (frontmatter contract and
  duplicate-prose gate are already in place).
