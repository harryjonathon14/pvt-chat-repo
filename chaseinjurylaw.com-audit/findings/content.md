# Content Quality & E-E-A-T — chaseinjurylaw.com

## Score: 72/100

## What works
- **Real, specific legal writing.** The problem guides cite actual Florida Statutes (§440.09
  causation, §440.13 medical care and the 3-business-day authorization response, §440.20 payment
  suspension, §440.192 Petitions for Benefits, §440.205 retaliation) and link out to
  flsenate.gov and myfloridacfo.com. That is the substance Google's helpful-content systems and
  AI answer engines reward.
- **"Written & Reviewed By Michelle Chase, Esq." + "Last reviewed September 2026"** appear on the
  problem guides (verified via search-result extraction of
  `/florida-workers-comp-checks-stopped`, `/florida-employer-wont-report-work-injury`,
  `/florida-workers-comp-adjuster-not-responding`). This is a genuine E-E-A-T asset — and it is
  *inconsistent*: `/back-injuries`, city pages, and the blog post do not carry it.
- **A real author story.** `/about` is unusually good: Merchant Marine officer → FIU College of
  Law → Florida prosecutor → claimant-side workers' comp founder. That is experience Google can
  only get from the site — but see C3.
- **Compliance-aware claims.** "Millions recovered\*" carries a footnote
  ("Recoveries during Michelle Chase's legal career, including before founding Chase Injury Law.
  Past results do not guarantee similar outcomes."), and every review block carries the Florida
  Bar disclaimer. Reviews are attributed to initials + surname. This is the correct treatment and
  should not be changed.
- **FAQ depth.** `/workers-comp-faq` is a genuinely useful 20+ question resource organised by
  theme (reporting/deadlines, medical treatment, benefits, adjuster problems, settlement).

## Findings

### C1. A three-post blog on a 106-page site (High)
The sitemap shows only three posts, and two of them are template artefacts:
- `/blog/blog-post-title-two-t5my5-k4xmd-3tszl-fmgcf` → displays "Do You Need a Florida Workers'
  Compensation Attorney?" (content exists, slug is a placeholder)
- `/blog/blog-post-title-three-y3peb-4lwnz-tt2ds-ddatt` → **slug and title are still
  "blog-post-title-three"** (default Squarespace draft title)
- `/blog/what-to-do-after-a-work-injury-in-florida-wzjpw` → the only clean post
  ("What to Do After a Work Injury in Florida", authored by Michelle Chase, dated "Feb 3" with no
  year displayed; no Article schema, no internal links to service pages).

The blog index has no categories, and the author link points to `/blog?author=…`, which
**robots.txt disallows** (`Disallow:/*?author=*`) — so the author archive cannot be crawled or
indexed at all.

**Fix:** (1) rename or unpublish `blog-post-title-three`; (2) rewrite the `blog-post-title-two`
slug to `/blog/do-you-need-a-florida-workers-comp-attorney` with a 301; (3) publish a 2×/month
cadence built from the already-written FAQ answers; (4) create a real `/author/michelle-chase`
page (or point the byline at `/about`) instead of the robots-blocked query-string archive.

### C2. Two "about" pages split the firm story (Medium)
`/about` ("Michelle Chase | Florida Workers' Compensation Attorney") and `/chase-injury-law`
("Chase Injury Law | Get Legal Support Today") both carry a "Hurt at work?" H1 and the founding
narrative. One should be the entity/brand page (firm: NAP, admissions, memberships, offices) and
one the person page (Michelle: bio, credentials, bar number, cases). Right now they compete.

### C3. The best E-E-A-T facts about the attorney are not on the website (High)
Verified off-site (The Florida Bar directory, member #124426):
- admitted **09/26/2016**, 10-year discipline history **none**
- law school **FIU College of Law**
- county **Broward**, circuit **17**
- bar section **Workers' Compensation Law**
- office **2335 E Atlantic Blvd Ste 200, Pompano Beach, FL 33062-5244**

None of it — no bar number, no admission year, no law school, no office address, no
"Member in Good Standing" — appears anywhere on chaseinjurylaw.com (no address appears on `/`,
`/about`, or `/contact`). For a YMYL legal site whose differentiator *is* the individual attorney,
this is the single largest unused trust asset, and it is also why the site cannot rank in local
packs (see Local).

**Fix:** add an "Attorney credentials" block to `/about` (bar #124426, admitted 2016, FIU Law,
Broward County, Workers' Compensation section, member in good standing) with `Person` +
`sameAs` schema pointing to the Florida Bar profile and Justia profile.

### C4. Brand-name inconsistency: "Chase Injury Law" vs "Chase Injury Group" (High)
The live meta description of `/contact` reads:
> "Get personalized legal support at **Chase Injury Group**. Contact us today for expert
> assistance with your injury case and legal needs."

The rest of the site, the Florida Bar, Justia and Yelp all say **Chase Injury Law**. A different
firm name in a meta description is an entity-resolution error: it can surface in SERPs, and it
feeds the "which entity is this?" ambiguity that damages local and AI-answer performance. It also
appears to be leftover boilerplate from a template.

**Fix:** correct the `/contact` SEO description (and audit every page's SEO description field in
Squarespace → Page Settings → SEO for the same leftover).

### C5. Thin acquisition pages with sales-led metadata (Medium)
- `/thankyou`: ~90 words of body copy, description = "Expert Florida workers' compensation legal
  assistance. Contact Chase Injury Law for a free consultation…", indexed in the sitemap.
- `/landing-page`: title "Work Comp Call Now — Chase Injury Law", one hero + form.
- `/contact`: ~120 words, no NAP, no hours, no map, no "what happens next" expectations.

**Fix:** noindex `/thankyou` and `/landing-page`; expand `/contact` into a real location/contact
page (address, map embed, hours, parking, response-time expectation, languages, what to bring).

### C6. No case results, no press, no awards, no memberships (Medium)
The site asserts "Millions recovered" and "Former prosecutor" but shows no case results, no
settlement examples (anonymised), no verdicts, no recognitions, no bar-committee or association
memberships (e.g. Florida Workers' Advocates, Broward County Bar), no speaking/media. Competitors
in this market publish all of it.

### C7. Review proof is display-only and thin (Medium)
The homepage carousel shows 9 testimonials (all 5★, initials + surname) and city pages reuse 3 of
them. Off-site, the third-party footprint is small: **Yelp shows 2 reviews (5.0)** for
"Michelle Chase, Esq - Chase Injury Law". Review volume is a local-pack and trust input; two
reviews will not move a map pin.
**Do not** add `AggregateRating`/`Review` schema for on-site testimonials (Google does not grant
review rich results for self-hosted reviews of a business) — instead grow third-party reviews.

### C8. Content-to-geography honesty risk (Medium)
46 city pages state statewide representation from a single Pompano Beach office, and several
(Gainesville, Pensacola, Panama City, Tallahassee, Lake City, St. Augustine, Daytona Beach)
are 250–500 miles away. The pages are written carefully ("Many parts of a case can be handled
remotely"), which helps, but Google's guidance on location pages still expects demonstrable local
presence. Mitigation is content, not more pages: local adjuster/court detail (e.g. OJCC district
offices, local judges/mediators), local employer/industry proof, and eventual physical
presence or meeting-space arrangements.
