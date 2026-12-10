# AI Search Readiness (GEO/AEO), Agent Readiness & Local — chaseinjurylaw.com

## AI Search Readiness score: 45/100
## Local SEO score: 58/100

---

## A. AI crawler access

`robots.txt` lists 27 AI user agents as a bare group with **no directives**, followed by a
separate `User-agent: *` group. Under RFC 9309 the AI group inherits nothing, so those crawlers
fall back to `*`, which allows page content and blocks only `/config`, `/search`, `/api/`,
`/static/`, and parameterised views.

- **Crawlability for AI: allowed** (GPTBot, ClaudeBot, CCBot, Google-Extended, Applebot-Extended,
  Bytespider, Amazonbot etc. can read the pages). This is the right posture for a firm that wants
  to be cited in AI answers.
- **Clarity: poor.** A 27-line block that does nothing invites accidental breakage later. Either
  delete the block or add explicit `Allow: /` lines so intent is legible.
- **`/llms.txt`: absent.** The fetch of `/llms.txt` fails; it is not in the sitemap, robots.txt,
  or referenced anywhere.

## B. Citability (this is the strong half)

The problem guides are unusually citable: statutory citations, tight answer paragraphs, and
"Last reviewed <Month Year>" provenance. `fixes/03-faqpage-schema.jsonld` plus an "ai.txt"/llms.txt
turn that into machine-readable form.

**Weaknesses that cost citations:**
1. **No answer-first summaries.** Pages open with atmosphere ("A work injury can quickly turn into
   a maze of adjusters, doctors…") before stating the fact. Assistants extract the first 1–2
   sentences. `/florida-workers-comp-claim-denied` etc. should open with a 40–60 word direct
   answer ("In Florida, a denied workers' comp claim can be challenged by filing a Petition for
   Benefits under §440.192 within two years of the injury…").
2. **No FAQ schema, no HowTo schema** — the markup gap in `findings/schema.md`.
3. **No stable entity block.** No address, no hours, no bar number anywhere in HTML.
4. **Duplicate/conflicting pages** (two Naples pages, three "Hurt at work?" H1s) split the
   evidence an assistant would use.
5. **No dateModified exposure** (no `Article` markup; blog dates show as "Feb 3" with no year).

## C. Agent readiness (WebMCP / forms / booking)

- No `llms.txt`, no Markdown alternates, no WebMCP annotations, no `/.well-known/` files.
- The only machine-actionable surface is the contact form (a Squarespace form) and the Clio Grow
  chat, neither of which exposes a structured API or schema-described action. No online booking.
- `SiteNavigationElement`/`SearchAction` absent; site search exists but is `Disallow`ed in robots.

**Agentic fraction estimate: 1/6** capabilities present (form submission only; no booking, no
structured service catalogue, no pricing/fee policy as data, no location data, no FAQ data).
Treat as an estimate, not a measurement.

## D. Search & Entity Grounding Check (WebSearch proxy — 2026-12-10)

Method: SERP retrieval for brand + category queries; proxies what an assistant's retrieval layer
would surface. Not a live ChatGPT/Perplexity/AI-Overviews measurement.

| Query | What surfaces | Site present? |
|---|---|---|
| `"Chase Injury Law" Michelle Chase workers compensation Florida` | chaseinjurylaw.com/about, Florida Bar profile (#124426), Justia profile, chaseinjurylaw.com checks-stopped guide | **Yes** — brand search is clean and deep pages are indexed |
| `workers compensation attorney Pompano Beach FL` | Justia directory, Graves Law (strong location page), LII/Cornell directory, Expertise.com, FindLaw | **No** — the site is absent from the top organic set; directories and Graves own the query |
| `"Chase Injury Law" Pompano Beach reviews` | Justia (claimed profile), Florida Bar, **Yelp (5.0, 2 reviews)** | Partially — off-site profiles, not the site |

Entity read: an assistant asked "who handles workers' comp in Pompano Beach" has **no site-side
entity block and only two visible third-party reviews** to anchor a recommendation; it will cite
Justia/Yelp/directory content instead. That is the core GEO gap — not crawl access.

## E. Off-site entity consistency

| Field | chaseinjurylaw.com | Florida Bar (member 124426) | Justia | Yelp |
|---|---|---|---|---|
| Name | Chase Injury Law / "Chase Injury **Group**" on `/contact` meta ⚠ | Chase Injury Law | Chase Injury Law | Michelle Chase, Esq - Chase Injury Law |
| Address | **absent** ⚠ | 2335 E Atlantic Blvd Ste 200, Pompano Beach, FL 33062-5244 | 2335 E. Atlantic Blvd Suite 200, Pompano Beach, FL 33062 | 2335 E Atlantic Blvd |
| Phone | 954.688.4858 (+ text 305.697.0594) | 954-688-4858 | (954) 688-4858 | (via profile) |
| Email | info@chaseinjurylaw.com | listed | — | — |
| Bar # | absent | 124426 | — | — |

**Contradictions:** (1) "Chase Injury Group" vs "Chase Injury Law"; (2) the site publishes no
address while three authoritative sources publish one; (3) the site has a second phone number for
SMS that appears nowhere off-site. Everything else is consistent — better than most 1-attorney
firms.

## F. Local SEO

**Strengths:** dedicated Pompano Beach page with real local colour; `/where-we-help` regional hub;
Florida Bar + Justia + Yelp profiles exist and largely agree; "statewide, remote-capable" claim is
handled honestly in copy.

**Gaps:**
1. **No NAP on the site** — no address on `/`, `/about`, `/contact`; footer is **hidden on the
   homepage** (`hideFooter: true` in the page settings). Google cannot reconcile the brand with a
   location.
2. **Google Business Profile status unverified in this audit** (no Google Maps listing surfaced in
   retrieval; Yelp shows 2 reviews). If a GBP exists it is not being fed by the site; if it doesn't,
   that is the single biggest local lever available.
3. **Review velocity ~0.** 9 testimonials on-site, 2 on Yelp, unknown on Google.
4. **No `LocalBusiness`/`LegalService` schema** (see schema findings) and no embedded map.
5. **46 city pages from one Pompano Beach address** — the furthest (Pensacola, 500+ miles) have no
   plausible local proof. Recommend: keep the 12–15 South/Central Florida cities with real
   referral logic, and for the rest add concrete local substance (OJCC district office, local
   mediators/judges, local employers/industries, travel/meeting arrangements) or consolidate.
6. **No hours, no languages, no parking/access info, no "what to bring"** — the things people ask
   before calling.
