# Technical SEO — chaseinjurylaw.com

Audit date: 2026-12-10 · Method: HTTP header inspection (`httpheaders` API), head-tag extraction
(microlink data rules), sitemap/robots parsing, sampled page fetches. No server-side crawl of all
106 URLs was possible from this environment (see Limitations in the main report), so site-wide
claims below are stated with their evidence.

## What works

- **HTTPS everywhere with clean canonicalisation.** `http://chaseinjurylaw.com` and
  `https://chaseinjurylaw.com` both return `301 → https://www.chaseinjurylaw.com/`. There is no
  http/https or www/non-www duplicate cluster.
- **Self-referencing canonicals** on every sampled page (`/`, `/home`, `/contact`, `/thankyou`,
  `/landing-page`, `/naples-workers-comp-lawyer`, `/chase-injury-law`,
  `/florida-workers-compensation-attorney`). No cross-canonical mistakes detected.
- **Real 404 status codes.** `/nonexistent-page-xyz` returns `HTTP/1.1 404 Not Found` (not a
  soft-404, not a 200).
- **robots.txt allows content crawling** and correctly blocks `/search`, `/api/`, `/config`,
  parameterised blog views (`?tag=`, `?author=`, `?view=`) and Squarespace JSON views. The sitemap
  is declared in robots.txt.
- **HSTS is enabled** (`Strict-Transport-Security: max-age=15552000`) and `X-Content-Type-Options:
  nosniff` is present.
- **Squarespace CDN** serves compressed HTML (`content-encoding: gzip`), images with `?format=`
  width parameters, and long-lived asset caching on the CDN host.

## Findings

### T1. Sitemap is a template dump, not a curation (High)
`/sitemap.xml` contains **106 URLs**, of which:
- **103/106 are declared `changefreq: daily`** and **102/106 `priority: 0.75`** (only `/home`
  is 1.0 and the three blog URLs are 0.5). Daily changefreq on a static disclaimer page is
  noise; Google ignores both fields, but the signal is that nobody has reviewed the sitemap.
- It includes **`/home`**, which is a duplicate of `/` and canonically points to `/`
  (`canonical: https://www.chaseinjurylaw.com/`, identical title/H1/description). The sitemap
  therefore advertises a URL it does not want indexed.
- It includes **`/thankyou`** (post-submission confirmation page) and **`/landing-page`**
  (paid-media landing page), both returning `200` with **no `meta robots` tag** — i.e. both are
  indexable, thin, and now advertised.

Evidence: `raw/sitemap-inventory.json`, `raw/head-and-headers.json`.

**Fix:** in Squarespace → Settings → SEO, exclude `/home`, `/thankyou`, `/landing-page`,
`/disclaimer` from the sitemap; set **SEO → Hide page from search engines** (adds `noindex`) on
`/thankyou` and `/landing-page`; leave `/landing-page` indexable only if it is meant to rank
(it is a PPC page with a single form and no unique content, so it is not).

### T2. Two live, indexable pages competing for "Naples workers' comp lawyer" (High)
Both of these return `200`, are self-canonical, are in the sitemap, and have different titles,
H1s and body copy for the same city and the same intent:

| URL | Title | H1 |
|---|---|---|
| `/naples-workers-comp-lawyer` | Hurt at Work, Naples? — Chase Injury Law | Injured at Work in Naples? |
| `/naples-workers-compensation-lawyer` | Hurt at Work, Naples? Get Help Now! — Chase Injury Law | Injured at Work in Naples, Florida? |

Neither page links to the other. This is textbook keyword cannibalisation: two URLs split
internal links, crawl budget and any ranking signal for one query.

**Fix:** pick one (the `-workers-comp-lawyer` slug matches 38 of the 47 city URLs — keep that one),
301 the other into it via Squarespace URL redirects, then port any unique copy
(the second page has the stronger Collier County employer/landmark detail) into the survivor.

### T3. Duplicate H1 across unrelated URLs (Medium)
"Hurt at work?" is the H1 on `/` (as "Hurt at Work? The insurance company has a team…"),
`/chase-injury-law`, and `/florida-workers-compensation-attorney`. The latter two are
strategic-money pages whose H1s give Google and AI assistants no topic separation.

**Fix:** one H1 per intent — e.g. `/florida-workers-compensation-attorney` →
"Florida Workers' Compensation Attorney"; `/chase-injury-law` → "Chase Injury Law: Workers'
Compensation Representation for Injured Floridians".

### T4. Security headers are thin (Medium)
Present: HSTS (`max-age=15552000`, no `includeSubDomains`/`preload`), `X-Content-Type-Options`,
`X-Frame-Options: SAMEORIGIN`.
Missing: **Content-Security-Policy**, **Referrer-Policy**, **Permissions-Policy**.
Also malformed: `X-Frame-Options: SAMEORIGIN, SAMEORIGIN` (duplicated value on the homepage —
two components each set the header; some browsers reject the combined value and fall back to no
protection).

These are not ranking factors, but they are trust signals for a YMYL legal site and the
duplicated value is a defect. Squarespace does not expose all of these on lower plans — TLS is
fine, so treat CSP/Referrer-Policy as "add via a Cloudflare proxy or upgrade plan" items, not
emergencies.

### T5. HTML payload is heavy and the homepage carries a hero video (Medium)
Observed homepage: `content-length: 144,596` **gzipped** (≈ 600 KB+ of HTML before compression),
plus a video block ("Play video"), a 2500w hero portrait, and a review carousel. Squarespace
ships large DOMs; this is the main LCP risk on mobile. `/contact` is 126 KB gz, `/chase-injury-law`
129 KB gz — i.e. the weight is template-driven, not page-specific.

**Fix:** drop the autoplay/hero video on mobile (or use a poster image), request the hero portrait
at `format=1000w` (not 2500w) and convert to WebP/AVIF via the Squarespace CDN parameters.

### T6. Third-party chat widget loads on every page (Medium)
"Clio Grow" chat/ intake widget (with a language switcher and intake categories) is injected
site-wide, including on legal-content pages. It adds blocking JS, layout shift and a third-party
cookie surface. There is no visible cookie banner (`isCookieBannerEnabled: false` in the site
JSON) — a compliance exposure for a Florida firm running intake.

### T7. No breadcrumbs, shallow internal architecture (Medium)
There is no visible breadcrumb trail and no `BreadcrumbList` markup on sampled pages. 24 injury
pages and 47 city pages hang off two hub pages (`/injuries-we-handled`, `/where-we-help`), with
sibling links only. The `/where-we-help` hub links **32** of the 47 city pages; the remaining 15
(e.g. `/deerfield-beach-…`, `/davie-…`, `/plantation-…`, `/weston-…`, `/pembroke-pines-…`,
`/miramar-…`, `/hallandale-beach-…`, `/dania-beach-…`, `/aventura-…`, `/delray-beach-…`,
`/boynton-beach-…`, `/sunrise-fl-…`, `/broward-county-…`, `/bonita-springs-…`,
`/naples-workers-compensation-lawyer`) are reachable only through sibling modules — an orphan
risk and a crawl-depth penalty on a 106-URL site.

**Fix:** add the missing cities to `/where-we-help` (or split that hub into four regional hubs
that are themselves linked from the main hub), and add visible breadcrumbs + `BreadcrumbList`.

### T8. Indexation hygiene on low-value pages (Low)
`/disclaimer`, `/thankyou`, `/landing-page`, `/one-time-change` all sit in the sitemap at the same
priority as money pages. `/thankyou` title is "Thank You! | Get Legal Help Today — Chase Injury
Law" with a **sales-led meta description** ("Expert Florida workers' compensation legal
assistance. Contact Chase Injury Law for a free consultation…"). A confirmation page should not be
optimised for acquisition.

### T9. AI-crawler directives in robots.txt are ambiguous (Low → see AI report)
27 AI user-agents (GPTBot, ClaudeBot, CCBot, Google-Extended, Applebot-Extended, Bytespider,
Perplexity-adjacent bots, etc.) are listed as a group with **no rules attached**. In RFC 9309
parsing, a group with no rules falls through to `User-agent: *`, so those bots are governed by the
general rules — which is fine (content is crawlable). But the block reads as if it were written to
do something it does not do. Two consequences: nobody can tell whether AI crawling was intended to
be allowed or blocked, and there is no `/llms.txt`.
