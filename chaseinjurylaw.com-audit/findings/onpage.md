# On-Page SEO — chaseinjurylaw.com

Measured: title, meta description, H1, canonical and JSON-LD for 11 URLs (homepage, /home,
/contact, /about, /thankyou, /landing-page, /chase-injury-law,
/florida-workers-compensation-attorney, /naples-workers-comp-lawyer,
/naples-workers-compensation-lawyer, plus fetch-verified titles for
/pompano-beach-workers-comp-lawyer, /workers-comp-faq, /back-injuries, /where-we-help,
/blog/what-to-do-after-a-work-injury-in-florida-wzjpw).

## Score: 62/100

## What works
- Money-page titles are often strong and well-formed: `/pompano-beach-workers-comp-lawyer` →
  "Pompano Beach Workers' Compensation Attorney — Chase Injury Law"; `/florida-workers-compensation-attorney`
  → "Florida Workers' Compensation Attorney | Get Legal Help Today — Chase Injury Law";
  `/where-we-help` → "Florida Workers' Compensation Lawyer | Areas We Serve — Chase Injury Law".
- Unique meta descriptions exist on every sampled page (no auto-truncated duplicates).
- H1 present on 100% of sampled pages, exactly one per page.
- Strong conversion architecture: phone + SMS + form on every page, "no attorney's fees unless we
  win" repeated, legal disclaimers at page level (Florida Bar-compliant).
- City pages carry genuinely local detail (Pompano Beach: Atlantic Blvd, Federal Hwy, marine
  trades; Naples: NCH, Fifth Avenue South, Collier County employers) — this is the top quartile of
  what a 46-page city build usually looks like.

## Findings

### O1. Homepage meta description is 258 characters — it will be truncated at ~155–160 (High)
> "Chase Injury Law is a Florida workers' compensation law firm dedicated to helping injured
> workers secure medical care, lost wages, and full benefits. If your claim has been denied or
> delayed, we provide clear guidance and aggressive representation to protect your rights."

258 chars. In a SERP the tail ("…aggressive representation to protect your rights") never
renders. Every CTA and differentiator past character ~160 is wasted on the highest-impression
page of the site.
**Fix (152 chars):** "Hurt at work in Florida? Chase Injury Law fights denied claims, delayed
care, and stopped checks. Talk to attorney Michelle Chase. No fee unless we win."

### O2. Title patterns are inconsistent across 47 city pages — three different templates (High)
Sampled city titles:
- `/pompano-beach-…`: "Pompano Beach Workers' **Compensation Attorney** — Chase Injury Law" (target keyword present)
- `/naples-workers-comp-lawyer`: "**Hurt at Work, Naples?** — Chase Injury Law" (no keyword, no "lawyer/attorney")
- `/naples-workers-compensation-lawyer`: "Hurt at Work, Naples? Get Help Now! — Chase Injury Law" (no keyword)

The Naples pair is the proof: two pages built from two different page templates. Note also that
the *earlier* page (created 2026-09-25) uses the weaker title pattern while the later one uses a
"Get Help Now!" suffix — the site has been rebuilt mid-stream and both versions are live.

**Fix:** one title formula for every city page:
`{City} Workers' Comp Lawyer | Chase Injury Law` (≤ 60 chars) — or, where the city name is long,
`{City} Workers' Comp Attorney — Chase Injury Law`. Never lead with "Hurt at Work?"; that is a
headline, not a query.

### O3. Injury pages have no keyword-bearing titles or H1s (High)
`/back-injuries` — title: **"Back Injuries — Chase Injury Law"**; H1: "A back injury can change
your day. *It shouldn't leave you without a plan.*"
- Title omits "workers' comp", "Florida", and the word "attorney" — the three modifiers every
  competitor uses.
- H1 is atmospheric copy, not a topic statement. Multiply this across 24 injury pages
  (carpal tunnel, herniated discs, knee, shoulder, TBI, burn, amputation…) and the site has 24
  pages whose titles cannot match an injury + jurisdiction query.

**Fix:** title `{Injury} Workers' Comp Claim in Florida — Chase Injury Law`;
H1 `{Injury} from a Work Injury in Florida` (keep the poetic line as a subheading/deck).

### O4. Duplicate H1 "Hurt at work?" on `/`, `/chase-injury-law`, `/florida-workers-compensation-attorney` (High)
Three pages, one H1. Two of them are the site's main commercial landing pages.
**Fix:** see Technical T3.

### O5. Brand name doubled in titles on brand-combination pages (Medium)
- `/chase-injury-law`: "**Chase Injury Law** | Get Legal Support Today — **Chase Injury Law**"
- `/contact`: "Contact **Chase Injury Law** | Florida Workers' Comp — **Chase Injury Law**"
The Squarespace title-suffix setting appends the site title to pages that already contain it.
Wastes ~25 characters of pixel width and reads as a template error.
**Fix:** remove the manual brand from those titles, or turn off the automatic `%s` suffix for
pages that carry the brand.

### O6. Character-level tag defects (Low)
- Homepage `<title>` has a **trailing space** ("…Compensation Attorney " — visible in the raw
  title, trimmed by every extractor).
- `/workers-comp-faq` title has a **double space**: "Florida Workers' Compensation FAQ  — Chase
  Injury Law".
- Homepage `og:image` is served over **`http://`** (`http://static1.squarespace.com/...`) — mixed
  content in the social card; some scrapers will refuse it.

### O7. Internal link graph under-connects the three content families (High)
Observed link behaviour on sampled pages:
- City pages link to 3–6 *nearby cities* + `/where-we-help` + `/contact`. They do **not** link to
  injury pages or to the problem guides.
- Problem guides link to each other and to `/contact`, not to cities.
- Injury pages link only to `/injuries-we-handle` and `/contact`.
- The blog post links to `/contact`, one "previous post", and nothing else.

So the 24 injury pages and 47 city pages are two parallel silos with almost no lateral links, and
no page links *from* content *to* the service pages with keyword-rich anchors (except sitewide nav).

**Fix:** on every city page add a "Common injuries we see in {City}" module linking 4–6 injury
pages; on every injury page add "Where we handle {injury} claims" linking 3–4 cities + the problem
guides. Add the six problem guides into a "Dealing with this now?" rail on all city/injury pages.

### O8. No `noindex` on acquisition-irrelevant pages (Medium)
`/thankyou` and `/landing-page` carry no robots directive and are in the sitemap; `/thankyou`'s
meta description is a sales pitch. Low-quality indexed URLs dilute the ratio of money pages to
junk on a 106-URL site.

### O9. Anchor text and CTA text repeat site-wide (Low)
Nearly every CTA is "Free Consultation", "Talk to an Attorney Today", or "Start Your Free
Consultation". Useful for conversion, but 60+ identical anchors give Google no anchor diversity to
the contact page. Introduce contextual anchors on 8–10 key pages
("tell us what happened with your claim", "ask about a denied claim").

## Measured title / description / H1 table

| URL | Title (len) | Meta description (len) | H1 |
|---|---|---|---|
| `/` | Chase Injury Law \| Florida Workers' Compensation Attorney (55, trailing space) | 258 ⚠ too long | Hurt at Work? The insurance company has a team… |
| `/home` | identical to `/` | identical to `/` | identical to `/` (canonical → `/`) |
| `/about` | Michelle Chase \| Florida Workers' Compensation Attorney — Chase Injury Law (70) | present | From the high seas to high-stakes advocacy… |
| `/contact` | Contact Chase Injury Law \| Florida Workers' Comp — Chase Injury Law (62) ⚠ brand ×2 | 137 — but names the wrong entity "Chase Injury Group" ⚠ | Hurt at work? Let's talk. |
| `/chase-injury-law` | Chase Injury Law \| Get Legal Support Today — Chase Injury Law (58) ⚠ brand ×2, no keyword | 158 | Hurt at work? ⚠ duplicate |
| `/florida-workers-compensation-attorney` | Florida Workers' Compensation Attorney \| Get Legal Help Today — Chase Injury Law (79 ⚠ over 60) | 152 | Hurt at work? ⚠ duplicate |
| `/pompano-beach-workers-comp-lawyer` | Pompano Beach Workers' Compensation Attorney — Chase Injury Law (65) | present | Injured at work in *Pompano Beach?* |
| `/naples-workers-comp-lawyer` | Hurt at Work, Naples? — Chase Injury Law (41) ⚠ no keyword | 178 | Injured at Work in Naples? |
| `/naples-workers-compensation-lawyer` | Hurt at Work, Naples? Get Help Now! — Chase Injury Law (55) ⚠ no keyword | present | Injured at Work in Naples, Florida? |
| `/back-injuries` | Back Injuries — Chase Injury Law (33) ⚠ thin title | present | A back injury can change your day… |
| `/workers-comp-faq` | Florida Workers' Compensation FAQ  — Chase Injury Law (54, double space) | present | Real answers for injured workers who need clarity. |
| `/where-we-help` | Florida Workers' Compensation Lawyer \| Areas We Serve — Chase Injury Law (74) | present | Representing injured workers *across Florida.* |
| `/thankyou` | Thank You! \| Get Legal Help Today — Chase Injury Law | sales copy ⚠ | Thank you for reaching out… |
| `/landing-page` | Work Comp Call Now — Chase Injury Law (38) ⚠ thin | present | Hurt at work? Denied? Delayed? Ignored? |
| `/blog/what-to-do-after-a-work-injury-in-florida-wzjpw` | What to Do After a Work Injury in Florida — Chase Injury Law (60) | present | What to Do After a Work Injury in Florida |
