# Structured Data — chaseinjurylaw.com

## Score: 18/100

## What exists (verbatim, extracted from `<head>` of every sampled page)

```json
{
  "@context": "http://schema.org",
  "@type": "WebSite",
  "url": "https://www.chaseinjurylaw.com",
  "name": "Chase Injury Law",
  "description": "",
  "image": "//images.squarespace-cdn.com/content/v1/69fca55261473374e2b58047/5176fc9b-8969-441f-9f94-d0bf848a51b1/ChatGPT+Image+May+23%2C+2026%2C+01_56_41+PM.png"
}
```

That is the **entire** structured-data footprint: one `WebSite` node, identical on `/`, `/home`,
`/contact`, `/about`, `/thankyou`, `/landing-page`, `/back-injuries`, `/naples-*`,
`/chase-injury-law`, `/florida-workers-compensation-attorney` (10/10 sampled pages).

Defects inside even that one node:
- `@context` uses **`http://schema.org`** (https is canonical).
- `description` is an empty string.
- `url` has no trailing slash, unlike the canonical `https://www.chaseinjurylaw.com/`.
- `image` is protocol-relative and points at the 733 KB PNG.
- No `publisher`/`Organization` link, no `potentialAction`/`SearchAction`.

## What is missing (and why it matters here)

| Missing type | Where it belongs | Impact |
|---|---|---|
| `LegalService` / `Attorney` (or `ProfessionalService`) with `address`, `telephone`, `areaServed`, `openingHours`, `priceRange`, `sameAs`, `founder`, `knowsAbout` | Sitewide / `/contact` / `/about` | The single highest-value addition: this is what feeds Google's entity understanding, the knowledge panel, local results, and AI assistants answering "who is a workers' comp lawyer in Pompano Beach". **The NAP data exists and is verified** (Florida Bar #124426, 2335 E Atlantic Blvd Ste 200, Pompano Beach FL 33062, 954-688-4858) — it just isn't on the page. |
| `Person` (Michelle Chase) with `jobTitle`, `alumniOf`, `memberOf`, `hasCredential` (bar #124426), `sameAs` (Florida Bar, Justia, LinkedIn, Yelp) | `/about` | E-E-A-T entity signal for a single-attorney firm. |
| `FAQPage` | `/workers-comp-faq` (20+ Q&As), `/back-injuries` (5 Q&As), `/pompano-beach-…` (7 Q&As), every city page (4–7 Q&As), `/where-we-help` (3), `/about` (3) | The site already has the content. Markup makes it machine-readable and is the cheapest win on the site. (Note: FAQ rich results are now limited in Google Search, but FAQPage still drives AI/assistant extraction and grounding.) |
| `BreadcrumbList` | All pages | No breadcrumbs exist at all (visual or markup). |
| `Service` + `areaServed` (City) | Each of the 47 city pages | Ties city page → entity → service. |
| `Article`/`BlogPosting` with `author` → Person, `datePublished`, `dateModified`, `reviewedBy` | 3 blog posts + 6 problem guides | Supports the "written & reviewed by" claim that is currently only prose. |
| `VideoObject` | Homepage (hero video block) | If the video is self-hosted; otherwise YouTube markup. |
| `HowTo` | `/blog/what-to-do-after-a-work-injury-in-florida` (explicit Step 1–4 structure) | The post is literally a HowTo. |
| `MedicalWebPage` / `MedicalCondition` | 24 injury pages | Optional; only if medically reviewed copy is accurate. |

## Constraints (do not break these)

- **No `Review`/`AggregateRating` for the on-site testimonials.** They are first-party reviews of
  the firm; Google no longer shows review rich results for self-serving reviews, and marking them
  up risks a structured-data manual action. Keep them as visible prose only.
- **`LegalService` must not assert `aggregateRating`, `award`, `priceRange` or `openingHours`
  values that have not been confirmed** by the firm. Everything in the Ready-to-Paste Fix Kit that
  is unverified is marked `TO CONFIRM`.
- Florida Bar advertising rules: any "specialist"/"certified" language requires actual board
  certification. Do not add `hasCredential: Board Certified` — Michelle Chase is **not** listed as
  board certified in the Bar directory; only "Sections: Workers Compensation Law".

## Ready-to-paste files
- `fixes/01-legal-service-schema.jsonld`
- `fixes/02-person-michelle-chase-schema.jsonld`
- `fixes/03-faqpage-schema.jsonld`
- `fixes/04-breadcrumb-schema.jsonld`
- `fixes/05-website-schema-replacement.jsonld`
