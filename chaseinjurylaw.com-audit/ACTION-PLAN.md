# Action Plan — chaseinjurylaw.com

**Audit date:** 2026-12-10 · **Health score:** 59/100 · **Recheck date:** 2027-01-09
**Surfaces used:** Codebase/CMS (Squarespace) · Off-Site Accounts · Hosting/DNS

Legend — Priority: **P0** blocks value now · **P1** within 1 week · **P2** within 1 month ·
**P3** backlog. Effort: S (<2h) · M (half day) · L (multi-day).

---

## Quick Wins — Days 1–7

| # | Action | Priority | Surface | Effort | Unblocks / depends on | Verify / falsify check | Leading indicator |
|---|---|---|---|---|---|---|---|
| 1 | Deploy `fixes/01-legal-service-schema.jsonld` + `fixes/05-website-schema-replacement.jsonld` in Settings → Advanced → Code Injection → Header | P0 | Codebase/CMS | S | Independent | Schema Markup Validator: LegalService + WebSite, 0 errors; NAP string identical to Florida Bar listing | Site appears in Google's entity results for the firm name; GBP/knowledge panel reconciles |
| 2 | Deploy `fixes/02-person-michelle-chase-schema.jsonld` on `/about` | P0 | Codebase/CMS | S | Depends on #1 (shared @id) | Rich Results Test: Person with `hasCredential` 124426, 0 errors | Knowledge panel / entity match for "Michelle Chase attorney Pompano" |
| 3 | Deploy `fixes/03-faqpage-schema.jsonld` on `/workers-comp-faq` | P0 | Codebase/CMS | S | Independent | Validator: FAQPage, 8 questions, all text visible on page | Impression uplift on question queries in GSC (when access is available) |
| 4 | Add a visible NAP + credentials block to `/contact` and `/about` (2335 E Atlantic Blvd Ste 200, Pompano Beach FL 33062 · 954-688-4858 · Bar #124426 · admitted 2016) | P0 | Codebase/CMS | S | Feeds #1 | Text-match NAP to the Bar/Justia/Yelp strings | GBP "website" click-through; calls from organic |
| 5 | Fix the `/contact` meta description — remove "Chase Injury Group" | P0 | Codebase/CMS | S | Independent | Fetch `/contact`, grep for "Chase Injury Group" → 0 hits | SERP snippet shows the right firm name |
| 6 | Replace the homepage meta description (258 → 146 chars, from `fixes/06-titles-and-descriptions.csv`) | P1 | Codebase/CMS | S | Independent | Field length 140–160, ends with a CTA | Homepage organic CTR in GSC |
| 7 | `noindex` `/thankyou` and `/landing-page`; remove both, plus `/home`, from the sitemap | P1 | Codebase/CMS | S | Independent | `<meta name="robots" content="noindex">` present; sitemap no longer lists them | Indexed-page count in GSC drops to money pages |
| 8 | 301 `/naples-workers-compensation-lawyer` → `/naples-workers-comp-lawyer` (merge unique Collier copy first) | P1 | Codebase/CMS | S | Must merge copy first | `curl -I` returns 301; sitemap shows one Naples URL | Naples page impressions consolidate |
| 9 | Unpublish `blog-post-title-three`; 301 `blog-post-title-two` → `/blog/do-you-need-a-florida-workers-comp-attorney` | P1 | Codebase/CMS | S | Independent | No `blog-post-title` slug anywhere in the sitemap | Blog crawl returns clean |
| 10 | Strip the trailing space from the homepage title, the double space from the FAQ title, and serve `og:image` over https | P2 | Codebase/CMS | S | Independent | Exact string match; `og:image` starts with `https://` | Social card renders on X/LinkedIn debuggers |
| 11 | Claim/verify Google Business Profile; set the website field to `https://www.chaseinjurylaw.com/` | P0 | Off-Site Accounts | M | Blocks Local and AI visibility | GBP verified; category = Workers' Compensation Attorney; NAP matches site | Impression growth in GBP Insights |

---

## Strategic Investments — Weeks 2–8

| # | Action | Priority | Surface | Effort | Unblocks / depends on | Verify / falsify check | Leading indicator |
|---|---|---|---|---|---|---|---|
| 12 | Rewrite the 24 injury-page titles and H1s to `{Injury} Workers' Comp Claim in Florida` / `{Injury} from a Work Injury in Florida` | P1 | Codebase/CMS | M | Depends on #6 (template decided) | All 24 titles contain "workers comp" + "Florida" | Impressions per injury URL in GSC |
| 13 | Standardise 47 city-page titles on one formula; keep the Pompano template | P1 | Codebase/CMS | M | Same | 10-page sample passes the formula | City-page CTR |
| 14 | Resolve the duplicate "Hurt at work?" H1 on `/chase-injury-law` and `/florida-workers-compensation-attorney`; de-duplicate the brand in those titles | P1 | Codebase/CMS | S | Independent | No two URLs share an H1 | Money-page query share |
| 15 | Add the 15 missing city links to `/where-we-help` (or split it into four regional hubs) | P1 | Codebase/CMS | M | Independent | Hub links 46 distinct cities | Crawl depth 2 for all city pages |
| 16 | Add visible breadcrumbs + `BreadcrumbList` (`fixes/04`) sitewide | P2 | Codebase/CMS | M | Independent | Rich Results Test passes on a city page | SERP breadcrumb replaces the URL |
| 17 | Add cross-silo modules: "Common injuries we see in {City}" on city pages; "Where we handle {injury} claims" on injury pages; a guide rail sitewide | P1 | Codebase/CMS | L | Depends on #12/#13 | ≥4 contextual links per city page | Internal link equity to money pages |
| 18 | Add answer-first 40–60 word summaries to the six problem guides | P1 | Codebase/CMS | M | Feeds #3 | First paragraph answers the title question with a statute cite | Featured-snippet and AI-answer pickup |
| 19 | Publish `/llms.txt` and replace the inert 27-agent robots block with explicit `Allow` rules (`fixes/07`) | P2 | Hosting/DNS | S | Independent | `/llms.txt` returns 200 text/plain | AI-referral traffic (once analytics exist) |
| 20 | Performance: mobile-off hero video, hero portrait at `format=1000w`, defer the Clio Grow widget to idle, reduce font subsets, add a consent banner | P1 | Codebase/CMS | M | Independent | Mobile PSI LCP improves; no Clio JS before first interaction | LCP p75 in PSI/CrUX |
| 21 | Content sprint: MMI, average weekly wage / TTD-TPD math, impairment ratings, IME, §440.205 retaliation, light duty, mileage, attorney fees under §440.34, case-process page | P1 | Codebase/CMS | L | Feeds #3 and #17 | 9 new pages, each answering its PAA question in the first 60 words | New keyword coverage; GSC impressions on question queries |
| 22 | Review-request workflow: every closed client → Google review ask; publish a reviews hub | P0 | Off-Site Accounts | M | Depends on #11 | GBP review count ≥10 within 60 days | Local pack rank |
| 23 | Citation build: Avvo, Lawyers.com, FindLaw, Martindale — identical NAP across all; correct the `Chase Injury Group` name anywhere it appears | P2 | Off-Site Accounts | L | Depends on #4 | 5 citations match the Bar address exactly | Entity reconciliation; map pack |
| 24 | Publish an anonymised case-results page with the firm's existing disclaimers | P2 | Codebase/CMS | M | Legal review | Page live, disclaimers present | Conversion rate on `/contact` |
| 25 | Spanish-language section for Broward County (`/es/…`) | P2 | Codebase/CMS | L | Depends on #21 | ≥5 Spanish pages with hreflang pairs | Spanish-query impressions |

---

## Do-not-do list (integrity)

- **No `Review`/`AggregateRating` schema** on first-party testimonials — not eligible and risks a
  structured-data action.
- **No board-certification or "specialist" claims** — the Bar directory shows section membership,
  not certification.
- **No more city pages** until the existing 47 have local substance; 37 of them are 150–500 miles
  from the office.
- **No hidden text, cloaking, or AI-directed instructions** in HTML, schema, or llms.txt.
- **Do not treat the performance score (55) as measured** — run PSI first, then re-score.

---

## 30-day recheck protocol (2027-01-09)

| # | Check | Pass condition |
|---|---|---|
| 1 | `curl` sitemap.xml | 104 URLs; no `/home`, `/thankyou`, `/landing-page` |
| 2 | `curl -I /naples-workers-compensation-lawyer` | 301 → `/naples-workers-comp-lawyer` |
| 3 | View-source `/about` | Bar #124426 + "Member in Good Standing" visible; Person JSON-LD valid |
| 4 | View-source `/contact` | Meta description has no "Chase Injury Group"; address + map present |
| 5 | Schema Markup Validator on `/`, `/about`, `/workers-comp-faq`, `/pompano-beach-workers-comp-lawyer` | 0 errors |
| 6 | PSI mobile on `/`, `/pompano-beach-…`, `/back-injuries`, `/contact` | LCP/INP/CLS recorded (baseline vs now) |
| 7 | `/llms.txt` | 200 text/plain |
| 8 | 10-city + 24-injury title audit | 100% contain "workers comp" (cities also contain the city name) |
| 9 | `/where-we-help` link count | 46 distinct city URLs |
| 10 | Assistant-visibility query set (`findings/geo-agentic-local.md` §D) | Record whether the site enters the `workers compensation attorney Pompano Beach FL` set |
| 11 | GBP reviews | ≥10, 4.5★+ average |
| 12 | GSC (once access is granted) | Indexed money pages up; `/thankyou`, `/landing-page` gone |

If checks 1–5 fail, the schema/entity work was not deployed — re-verify the code injection is in
the **Header** (sitewide) and not the per-page footer field, which Squarespace renders after the
JSON-LD block.
