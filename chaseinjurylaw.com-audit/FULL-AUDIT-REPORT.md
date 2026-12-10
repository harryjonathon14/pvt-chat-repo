# Full SEO Audit — chaseinjurylaw.com

**Site:** https://www.chaseinjurylaw.com/ · **Audit date:** 2026-12-10
**Business type:** Single-attorney Florida workers' compensation law firm (Pompano Beach office, statewide practice)
**Framework:** [claude-seo](https://github.com/AgricIDaniel/claude-seo) v2.7.1 — full-site audit (technical, on-page, content/E-E-A-T, schema, sitemap, AI/GEO, SXO, local)

---

## Executive verdict

**SEO Health Score: 59 / 100.** The content is the best thing about this site; the plumbing around it is not.

This is a five-month-old Squarespace site (built April 2026, last content push October 2026) with
**106 published URLs**, six genuinely well-written statutory guides, 24 injury pages, 47 city pages
and an unusually honest attorney bio. Whoever wrote the copy understood Florida
workers' compensation law and wrote for injured workers rather than for search engines. That
foundation is worth more than most competitors' entire sites.

Three things are holding it at 59:

1. **The site is invisible to machines.** It has exactly **one JSON-LD block** — a defective
   `WebSite` node — on every page. No `LegalService`, no `Person`, no `FAQPage`, no
   `BreadcrumbList`, no `Article`. Schema scores 18/100.
2. **The firm's strongest trust assets live off-site.** The Florida Bar lists Michelle Chase,
   member **#124426**, admitted 2016, FIU College of Law, at **2335 E Atlantic Blvd Ste 200,
   Pompano Beach, FL 33062**, phone **954-688-4858**. The website publishes **no address at all**
   (the homepage footer is switched off), and its `/contact` meta description names a different
   firm — "**Chase Injury Group**".
3. **Page-level discipline is inconsistent.** Three URLs share the H1 "Hurt at work?". Two live
   pages target the same Naples query. 24 injury pages carry titles like "Back Injuries — Chase
   Injury Law" with no "workers' comp" and no "Florida" in them. The homepage description is 258
   characters and gets cut in half in a SERP.

None of this is structural. Every fix below is within Squarespace's page settings or a header code
injection, except the content programme and the off-site authority work.

**What is genuinely at risk:** not a penalty — Google's location-page guidance and the
helpful-content systems both have a live question about 37 city pages that sit 150–500 miles from a
one-attorney office. The pages are carefully written ("many case steps can be handled remotely"),
which helps, but they need local substance rather than more pages.

---

## Coverage & data limitations

| Item | Status | Effect on this report |
|---|---|---|
| Sitemap + robots.txt | **Complete** — 106 URLs parsed, per-URL priority/changefreq/lastmod | Site-wide counts are exact, not estimates |
| Head/JSON-LD/canonical/robots extraction | **10 URLs** (`/`, `/home`, `/about`, `/contact`, `/thankyou`, `/landing-page`, `/chase-injury-law`, `/florida-workers-compensation-attorney`, `/naples-workers-comp-lawyer`, `/naples-workers-compensation-lawyer`) | Schema findings are exhaustive for the template; assume the same node sitewide (it is injected sitewide) |
| Body copy review | **15 URLs** rendered and read | Per-page depth statements are sampled, not exhaustive |
| Full 106-URL crawl | **Not performed** — egress in the audit environment is restricted to an allow-list; a bounded read-only proxy was used instead | No crawl-budget, redirect-chain or duplicate-body statistics sitewide |
| Core Web Vitals (PSI/Lighthouse/CrUX) | **Not measured** — API unreachable, no Chromium path | Performance score (55) is a *risk estimate* from HTML weight, hero video, fonts and third-party scripts. **No LCP/INP/CLS number is claimed.** |
| GSC / GA4 | **No credentials** | Indexation coverage, queries, CTR and traffic trends unverified |
| Backlinks | **Not measured** | No DA/PA, referring-domain or toxic-link claims. Off-site signals are limited to what search retrieval surfaced (Florida Bar, Justia, Yelp) |
| Google Business Profile | **Unverified** | No Maps listing surfaced in retrieval; must be confirmed by the firm |
| Mobile screenshots / WCAG / tap targets | **Not captured** — no headless browser | Do not treat mobile layout as verified |
| Keyword volumes/difficulty | **Not measured** — no paid keyword tool | Keyword table is prioritised by SERP composition; all numeric keyword fields are `null` |
| AI visibility | **Search & Entity Grounding Check (WebSearch proxy)** | Retrieval-proxy evidence, not a live ChatGPT/Perplexity/AI-Overviews measurement |

---

## Weighted score breakdown

| Category | Weight | Score | Weighted |
|---|---:|---:|---:|
| Technical SEO | 22% | 68 | 14.96 |
| Content Quality & E-E-A-T | 23% | 72 | 16.56 |
| On-Page SEO | 20% | 62 | 12.40 |
| Schema / Structured Data | 10% | 18 | 1.80 |
| Performance (CWV) | 10% | 55 *(estimate — not measured)* | 5.50 |
| AI Search Readiness | 10% | 45 | 4.50 |
| Images | 5% | 70 | 3.50 |
| **Total** | **100%** | — | **59.22 → 59 / 100** |

Score arithmetic is validated by `claude-seo validate_audit_data.py` (`status: PASS`, 7 checks).

---

## Top findings (in priority order)

1. **Structured data is a single defective `WebSite` node.** `@context: http://schema.org`,
   empty description, no publisher, no `LegalService`/`Person`/`FAQPage`/`Article`/`Breadcrumb`.
   The pages already contain the FAQ and credential content needed — it just isn't marked up.
2. **No NAP on the website.** The Florida Bar, Justia and Yelp all publish the same verified
   address/phone; the site publishes none. For a local professional practice this is the single
   most expensive omission.
3. **`/contact` meta description says "Chase Injury Group"** — a different firm name, in a live
   SERP snippet, on the highest-intent page on the site.
4. **Two pages target Naples, three pages share the H1 "Hurt at work?".** Cannibalisation on a
   brand-new domain where every signal counts.
5. **24 injury-page titles omit the only words that matter** ("workers' comp", "Florida"), and 47
   city titles follow three different templates — one of which ("Hurt at Work, Naples?") contains
   no keyword at all.
6. **`/thankyou` and `/landing-page` are indexable and in the sitemap**, `/home` duplicates `/`,
   and 103 of 106 sitemap rows are marked `changefreq: daily`.
7. **The blog is three posts, two of them Squarespace placeholders** (`blog-post-title-two`,
   `blog-post-title-three`), and the byline links to `?author=` which robots.txt disallows.
8. **Nothing is measured.** No `noindex` hygiene, no breadcrumbs, no FAQ markup, no llms.txt, and
   the performance work (hero video, 2500w portrait, sitewide chat widget) has never been run
   against PSI.

---

## Keyword opportunities (top 10 of 20 — full table in `findings/cluster-sxo.md`)

> No volumes or difficulty are claimed: no keyword tool was used. Priority = SERP composition ×
> existing on-site authority.

| # | Query | Page that should own it | State | Priority |
|---|---|---|---|---|
| 1 | pompano beach workers comp lawyer | `/pompano-beach-workers-comp-lawyer` | page exists, absent from top results (Justia, Graves, LII, Expertise, FindLaw own it) | P1 |
| 2 | workers comp claim denied florida | `/florida-workers-comp-claim-denied` | strong guide, no schema/answer block | P1 |
| 3 | workers comp checks stopped florida | `/florida-workers-comp-checks-stopped` | **already surfacing in retrieval** — strengthen it | P1 |
| 4 | workers comp adjuster not responding florida | `/florida-workers-comp-adjuster-not-responding` | thin SERP, winnable | P1 |
| 5 | can i be fired while on workers comp florida | **no page** | only a §440.205 paragraph inside another guide | P1 |
| 6 | carpal tunnel / herniated disc / knee injury workers comp florida | 24 injury pages | pages exist, titles omit "workers comp" | P1 |
| 7 | florida workers comp lawyer | `/florida-workers-compensation-attorney` | H1 duplicated with homepage | P1 |
| 8 | maximum medical improvement florida | **no page** | mentioned inside guides only | P2 |
| 9 | average weekly wage florida workers comp | **no page** | partial coverage | P2 |
| 10 | abogado de compensacion laboral florida | **no Spanish content** | Broward County service area | P2 |

**PAA / question layer:** 15 questions mapped. Eight are already answered on-site but **none are
marked up**. Five are unanswered and worth a page each: attorney fees under §440.34, average
weekly wage math, independent medical exams, case timelines, and OJCC mediation/hearing
procedure.

---

## Competitor snapshot

| Competitor | Why they win today | Where Chase can win |
|---|---|---|
| **Graves Law** (direct local) | Ranks for the Pompano Beach query; publishes a statutory deadline table and employer-level local detail | Chase's copy is better on adjuster problems, MMI disputes and settlement consequences; Chase has 46 city pages to Graves' handful |
| **Justia / Expertise / FindLaw** | Own the category SERPs; Michelle's Justia profile is already claimed and consistent | Directories can't answer "my checks stopped" — the guides can, once marked up |
| **Morgan & Morgan / Benenfeld** | Authority, reviews, Spanish-language sites, calculators | Long-tail statutory questions and hyper-local South Florida queries where the big firms publish generic pages |

**Content gap matrix (summary):** no page for MMI, AWW/TTD math, impairment ratings, IME,
retaliation, light duty, mileage, attorney fees, or case process; no case results; no Spanish;
no industry-injury pages; no office/NAP page.

---

## AI search & agent readiness

- **Crawl access: open.** robots.txt lists 27 AI agents as a group with **zero directives**; under
  RFC 9309 they fall through to the permissive `*` group, so GPTBot/ClaudeBot/CCBot etc. can read
  the site. Intent is illegible but the outcome is favourable.
- **`/llms.txt`: absent.**
- **Citability: high raw material, low extractability.** Statute-cited answers and "Last reviewed
  September 2026" provenance are exactly what assistants quote — but pages open with atmosphere
  ("A work injury can quickly turn into a maze of adjusters…") rather than a 40–60 word answer, and
  nothing is marked up.
- **Search & Entity Grounding Check (WebSearch proxy, 2026-12-10):**

| Query | Site present | What surfaced |
|---|---|---|
| `"Chase Injury Law" Michelle Chase workers compensation Florida` | ✅ | /about, Florida Bar #124426, Justia, /florida-workers-comp-checks-stopped |
| `workers compensation attorney Pompano Beach FL` | ❌ | Justia, Graves Law, LII, Expertise, FindLaw |
| `"Chase Injury Law" Pompano Beach reviews` | ❌ (profiles only) | Justia, Florida Bar, Yelp (5.0, 2 reviews) |
| `site:chaseinjurylaw.com` | ✅ | /contact, employer-reporting guide, adjuster guide |

**Entity consistency:** name ✅ (except "Chase Injury Group" on /contact), address ❌ (site silent,
three profiles agree), phone ✅ (plus an SMS number published nowhere else). Recheck 2027-01-09.

**Agentic capability: ~1/6** (form submission only; no booking, no structured service catalogue,
no location data as data, no FAQ data, no Markdown alternates, no WebMCP).

---

## Top 5 inline copy-paste fixes

### 1. Header code injection (sitewide) — deploy the entity block
`fixes/01-legal-service-schema.jsonld` + `fixes/05-website-schema-replacement.jsonld`
→ Squarespace → Settings → Advanced → Code Injection → **Header**. Every fact is verified against
the Florida Bar member directory.

### 2. `/about` page header — the attorney entity
`fixes/02-person-michelle-chase-schema.jsonld` (bar #124426, admitted 2016-09-26, FIU College of
Law, Workers' Compensation Law section member — **not** board certified; do not add that).

### 3. `/workers-comp-faq` — mark up the FAQs you already wrote
`fixes/03-faqpage-schema.jsonld` (8 Q&As, all verbatim from the page).

### 4. Fix the two worst metadata fields
```
/            description (258 → 146):
             Hurt at work in Florida? Chase Injury Law fights denied claims, delayed care and
             stopped checks. Talk to attorney Michelle Chase. No fee unless we win.

/contact     description (currently names "Chase Injury Group"):
             Call 954-688-4858 or send a message. Office in Pompano Beach, representing injured
             workers statewide. Free consultation, no fee unless we win.
```
Full 18-URL list: `fixes/06-titles-and-descriptions.csv`.

### 5. Three redirects / noindex decisions (Squarespace → Settings → Advanced → URL Redirects)
```
/home                         → /                      (301, then remove from sitemap)
/naples-workers-compensation-lawyer → /naples-workers-comp-lawyer   (301 after merging copy)
/thankyou                     → add noindex; remove from sitemap
/landing-page                 → add noindex; remove from sitemap
```

---

## Category findings

### Technical SEO — 68/100
Clean canonicals, clean www/https 301s, real 404s, gzip, HSTS. Damaged by: an unreviewed sitemap
(106 URLs, 103 `changefreq: daily`, `/home` advertised), the duplicate Naples pair, 15 city pages
missing from the `/where-we-help` hub, no breadcrumbs, and incomplete security headers
(no CSP/Referrer-Policy/Permissions-Policy; `X-Frame-Options: SAMEORIGIN, SAMEORIGIN` duplicated).
Detail: `findings/technical.md`.

### Content Quality & E-E-A-T — 72/100
Best-in-class-for-its-size legal writing with real statute citations; a genuinely distinctive
attorney story; compliant disclaimers. Held back by the missing credentials/NAP, the "Chase Injury
Group" contradiction, a three-post blog with two placeholder slugs, thin acquisition pages, and no
case results/awards/reviews growth. Detail: `findings/content.md`.

### On-Page SEO — 62/100
Good money-page titles, unique descriptions, one H1 per page — but three competing city-title
templates, keyword-free injury titles, duplicate H1s, a 258-character homepage description,
brand-doubled titles, tag-level whitespace defects, and two internal silos (city ↔ injury) that
never link to each other. Detail: `findings/onpage.md`.

### Schema — 18/100
One `WebSite` node. See `findings/schema.md` for the full missing-type table and the constraints
(no `Review`/`AggregateRating` for first-party testimonials; no board-certification claims).

### Performance — 55/100 *(estimated, not measured)*
144 KB gzipped homepage HTML, hero video + 2500w portrait, three font families with
devanagari/vietnamese/cyrillic subsets, sitewide Clio Grow widget, no cookie banner. Detail and the
measurement plan: `findings/performance-images.md`.

### AI Search Readiness — 45/100
Open crawl access, no llms.txt, no answer-first blocks, no entity data, absent from the category
retrieval set. Detail: `findings/geo-agentic-local.md`.

### Local SEO — 58/100
Real Pompano Beach page with local colour; verified consistent NAP off-site; but no on-site NAP,
no verified GBP, 2 Yelp reviews, and 37 city pages with no plausible local footprint. Same file as
above.

### Images — 70/100
Descriptive alt text, CDN width parameters; damaged by a 733 KB OG image over `http://` and
possible base64-inlined hero images (flagged, needs view-source confirmation).

---

## Deliverables in this folder

| File | What it is |
|---|---|
| `FULL-AUDIT-REPORT.md` | This report |
| `ACTION-PLAN.md` | Quick wins vs strategic investments, with verify/falsify checks and a 30-day recheck |
| `SEO-Audit-Report-chaseinjurylaw.com-full.html` | Interactive workbench (filters, copy buttons, checklist, Effort-vs-Impact quadrant) — open in a browser |
| `SEO-Audit-Report-chaseinjurylaw.com-20261210-0908.xlsx` | Multi-sheet workbook (categories, findings, keywords, PAA, action plan) |
| `audit-data.json` | Structured envelope, validated (`PASS`) by `validate_audit_data.py` |
| `findings/*.md` | Specialist detail: technical, onpage, content, schema, performance-images, geo-agentic-local, cluster-sxo |
| `fixes/` | Ready-to-paste Fix Kit: LegalService, Person, FAQPage, Breadcrumb, WebSite, 18-URL metadata CSV, robots/llms.txt |
| `raw/` | Evidence: `robots.txt`, `sitemap-inventory.json` (106 rows), `head-and-headers.json` |

PDF export was not generated: WeasyPrint requires system Pango libraries that are not installable
in this environment. The HTML workbench prints to PDF cleanly from any browser (File → Print →
Save as PDF).

---

## What would move the score fastest

| Action | Categories moved | Effort |
|---|---|---|
| Ship the three schema files + NAP block | Schema 18 → ~70, AI 45 → ~55, Local 58 → ~68 | Half a day |
| Fix metadata + the two duplicate-URL clusters | On-Page 62 → ~75, Technical 68 → ~78 | Half a day |
| Injury/city title + H1 rewrite | On-Page 75 → ~85 | 1–2 days |
| Answer-first blocks + llms.txt + GBP reviews | AI 55 → ~70 | 1 week |
| Content gaps (MMI, AWW, retaliation, IME, fees, process) | Content 72 → ~82 | 4–6 weeks |

Realistic 60-day target: **59 → 75**, with the largest single jump coming from the schema and
entity work that is already fully drafted in `fixes/`.
