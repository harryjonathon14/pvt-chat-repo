# Ready-to-Paste Fix Kit — chaseinjurylaw.com

| File | What it is | Where it goes |
|---|---|---|
| `01-legal-service-schema.jsonld` | `LegalService` node with verified NAP (Florida Bar #124426 address/phone), areaServed, service catalogue, `sameAs` | Sitewide — Squarespace → Settings → Advanced → Code Injection → **Header** |
| `02-person-michelle-chase-schema.jsonld` | `Person` node for Michelle Chase (bar number, admission date, FIU Law, memberships) | `/about` page → Page Settings → Advanced → Page Header Code Injection |
| `03-faqpage-schema.jsonld` | `FAQPage` built from Q&As that already exist verbatim on the site | `/workers-comp-faq` page header injection |
| `04-breadcrumb-schema.jsonld` | `BreadcrumbList` example (repeat per page) | Each page, after visible breadcrumbs are added |
| `05-website-schema-replacement.jsonld` | Corrected `WebSite` node (https context, description, publisher link) | Replace the Squarespace default on the homepage |
| `06-titles-and-descriptions.csv` | Current vs proposed title/description for 18 URLs with character counts | Squarespace → Page Settings → SEO (manual) |
| `07-robots-and-llms.md` | Explicit AI-crawler block + drafted `/llms.txt` | Hosting / code injection |

## Verified-facts gate

Every fact in the schema files above comes from one of:
- The site itself (phone numbers, email, service descriptions, FAQ answers).
- **The Florida Bar member directory, member 124426** (name, address, phone, bar number, admission
  date 2016-09-26, law school, section, standing).

## TO CONFIRM (do not publish until the firm confirms)

1. **`openingHours`** — not published anywhere; omitted from the schema.
2. **`priceRange`** — omitted. The site says "no attorney's fees unless we win", not a fee range.
3. **`alternateName: "Chase Injury Law, P.A."`** — the legal entity suffix is unconfirmed.
4. **`sameAs` list** — LinkedIn, Avvo, Google Business Profile URLs are not yet confirmed to exist;
   only the Florida Bar, Justia and Yelp URLs observed in search are included. Add the GBP map URL
   once verified (this is the highest-value `sameAs` entry).
5. **SMS number 305-697-0594** — published on the site but appears on no off-site profile; confirm
   it is the firm's and add it to NAP citations as a secondary phone (`contactPoint`).
6. **"Millions recovered"** — deliberately excluded from schema (a marketing claim is not a
   verifiable `award` or metric). Keep it in visible copy with the existing footnote.
7. **Board certification** — do NOT add. The Bar directory lists only a Workers' Compensation Law
   section membership, not certification.
