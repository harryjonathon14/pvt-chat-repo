# Dermatica.co.uk — Full SEO & Search Experience Audit

**Audit date:** 10 December 2026 (UTC)  
**Scope:** Public UK storefront, visible content and discoverability; no authenticated systems or paid SEO data.  
**Method:** Claude SEO full-audit framework (AgriciDaniel/claude-seo), adapted to the tools available in this session. This was a manually sampled, text-rendered review—not a browser/HTTP crawl.

## Executive verdict

Dermatica has a strong public-facing foundation for a clinically sensitive, subscription-led skincare brand: treatment and ingredient hubs are discoverable, the service model is explained, practitioner profiles are linked, and first-party educational content is available. The clearest growth opportunity is to connect that authority to high-intent non-brand searches with more explicit comparison, eligibility, safety, and product/category answers—and to make the evidence behind medical and efficacy claims effortless to inspect. **Provisional visible-surface score: 69.73/100**; this is a rubric score, not a measured ranking, traffic, or technical-health score. The biggest blocker to a confident diagnosis is missing raw HTML/headers, field performance, Search Console and a complete crawl.

**Top priorities**
1. **High — Build first-party comparison and decision content** for searches comparing Dermatica with Skin + Me and other UK personalised-prescription services; clarify fit, process, ongoing cost, follow-up and when an in-person clinician is more appropriate. Do not make unsupported superiority claims.
2. **High — Run a production technical pass** with raw response headers, rendered/raw HTML comparison, schema validation, mobile checks, Lighthouse/PageSpeed and a bounded internal crawl. The current access path cannot establish whether critical technical signals pass or fail.
3. **Medium — Strengthen the evidence-to-claim path** on treatment, ingredient and product pages: named clinical reviewer, source citations adjacent to material efficacy claims, study details, and consistent explanations of typical timelines and suitability.
4. **Medium — Clarify price/offer semantics and market scope** in the rendered interface. Parsed text shows repeated unlabelled `£24.99` / `£2.90` pairs and a UK/US market selector; visually verify they are clearly differentiated and consistent with the UK-specific offer.
5. **Medium — Expand answer coverage** for common decision questions (eligibility, treatment timelines, side effects, pregnancy/breastfeeding, subscription/cancellation, clinician review), using direct answers and links to the relevant treatment/ingredient/FAQ pages.

## Coverage and limitations

| Item | Result |
|---|---|
| Public page samples | 7 substantive pages: homepage, treatments, ingredients, About, How it works, Meet the team and Retinal PDP |
| Robots / sitemap | `robots.txt` fetched and declares `https://www.dermatica.co.uk/sitemap.xml`; sitemap index lists 5 child sitemaps. Four child files returned 42 listed URL entries in total (not deduplicated); the SkinLab post sitemap could not be retrieved. |
| Internal crawl | Not run; no claim of full-site coverage or site-wide issue counts. |
| Search discovery | WebSearch spot checks on brand, treatment, competitor/comparison and review queries. These are not rank tracking and do not expose live Google PAA consistently. |
| HTTP/TLS/security headers, redirect chain | Not measured. HTTPS URLs were used, but certificate, headers, status codes and redirect behavior were not inspected. |
| Raw source / JavaScript rendering / structured data | Not available through rendered-text fetch. No schema pass/fail can be asserted. |
| Core Web Vitals / accessibility / mobile | Not measured: no PSI/CrUX, Lighthouse, Playwright, screenshot or assistive-technology test. |
| Search Console / GA4 / paid data | No GSC, GA4, DataForSEO, backlink platform, or verified keyword volume/rank data. |
| AI agent readiness | `llms.txt` and the AI plugin manifest path were attempted but could not be fetched; absence is **not** established. No Lighthouse Agentic Browsing run. |
| Audit validator | Claude SEO’s bundled validation launcher reported its isolated runtime is not ready; setup was not run. JSON syntax, category weights and weighted score arithmetic were checked independently. |
| Freshness | Snapshot as of 10 Dec 2026; offers, ratings, staff and treatment details may change. Recheck live before deploying proposed copy. |

## Weighted score breakdown

Scores below are **provisional audit-rubric assessments**. For technical, schema, performance and AI checks, unavailable evidence is scored conservatively/neutral rather than treated as a confirmed defect. Do not compare this snapshot directly with a crawl- or field-data-based score.

| Category | Weight | Score | Weighted points | Takeaway |
|---|---:|---:|---:|---|
| Technical SEO | 22% | 80 | 17.60 | Robots and sitemap discovery work at the visible level; crawl/index/headers remain unverified. |
| Content quality | 23% | 76 | 17.48 | Strong treatment and ingredient breadth plus practitioner credentials; opportunity to tighten citations and decision support. |
| On-page SEO | 20% | 72 | 14.40 | Useful dedicated hubs and descriptive page titles; exact metadata, canonicals and full internal-link behavior not inspected. |
| Schema / structured data | 10% | 50 | 5.00 | Not testable from extracted text; validate rather than assume absent or invalid. |
| Performance / CWV | 10% | 50 | 5.00 | No lab or field measurement. |
| AI search readiness | 10% | 65 | 6.50 | Search-indexed brand/treatment material and clear entity signals are visible; crawler policy and agentic consumption are unknown. |
| Images | 5% | 75 | 3.75 | Descriptive image text is exposed for many hero, team, product and before/after images; alt quality and delivery performance untested. |
| **Total** | **100%** |  | **69.73 / 100** | **Provisional visible-surface score only.** |

## Findings by category

### Technical SEO — 80/100 provisional

**What works:** The accessible `robots.txt` contains a sitemap declaration. The sitemap index points to product, ingredient, treatment, other and SkinLab post inventories. Four child sitemaps were readable, exposing a clear public taxonomy (13 product, 8 treatment, 5 ingredient and 16 other listed URLs; entries are not deduplicated).

**Findings**
- **Medium — Complete sitemap and crawl validation.** The SkinLab child sitemap could not be retrieved, and no bounded crawl was run. This is a verification gap, not proof of a broken sitemap. **Fix:** test all five child maps with a crawler, record HTTP status, canonical URL, indexability, lastmod validity and internal discoverability; compare against GSC indexed pages. **Verify:** all intended canonical, indexable URLs are present; no stale, redirected, noindex or non-200 URLs are submitted.
- **Medium — Confirm indexability and rendering parity on money pages.** The rendered-text source cannot show response status, canonical, robots directives or raw-vs-JS differences. Prioritise `/`, `/treatments`, all treatment pages, `/ingredients`, shop PDPs and recent SkinLab articles. **Verify:** raw HTML and rendered DOM agree for title, canonical, robots, H1 and primary copy; important content does not depend on interaction to load.
- **Low — Verify stable market and URL canonicalization.** The team page's visible navigation offers United Kingdom and United States markets, while search-exposed copy says UK customers are supported. This may be correct country switching; confirm correct regional URLs, canonical/hreflang and no accidental duplicate indexation. Do not infer a hreflang defect from the selector alone.

**Not measured:** TLS/certificate, HTTPS and www redirects, response headers, security policy, URL status codes, robots path rules, hreflang, IndexNow, crawl depth/orphans, pagination and JS rendering.

### Content quality / E-E-A-T — 76/100 provisional

**What works:** `/about-us` explains the service and names its founder; the site links to practitioner profiles, including consultant dermatologists and listed professional credentials. Treatment pages cover acne, acne scars, ageing, hyperpigmentation, melasma, rosacea and skin glow. The ingredients hub describes active ingredients, strengths and treatment pathways. The product PDP sample includes full ingredients, use guidance, cautions and a user-trial footnote (54 respondents for the cited Retinal 0.1% study).

**Findings**
- **High — Turn clinical authority into verifiable, claim-level evidence.** Health-related advice and treatment claims deserve explicit provenance. Keep named reviewer, review/update date and source citations close to the relevant claims and provide a concise references section on treatment/ingredient articles. Clearly distinguish clinical evidence, customer reports and marketing claims. **Verify:** sample 10 high-traffic health pages; every material efficacy/safety assertion has a relevant source or a clearly attributed qualified expert, with the supporting study matching the stated population/outcome.
- **Medium — Make patient suitability and escalation paths consistently easy to find.** Pages address use and cautions, but the sample does not establish a uniform, prominent path for contraindications, side effects, urgent concerns or when remote treatment is not suitable. Add/reuse a medically reviewed eligibility and safety block with contextual links; have the clinical team approve it. **Verify:** the same block is present on relevant treatment/PDP/consultation entry points and is linked from each.
- **Medium — Explain outcomes without implying guaranteed results.** Homepage promises “Results from 6 weeks”; the broader site also describes results as variable and condition-dependent. Add nearby qualification and link to the relevant treatment-specific timeline/evidence. **Verify:** timelines are consistent by condition and explicitly framed as typical/variable, not guaranteed.
- **Low — Preserve transparency around user-study claims.** The Retinal PDP discloses 54 respondents and average rating. Keep this caveat adjacent to the claim and link to a fuller study/methodology note (duration, question wording, recruitment and limitations) if the claim is used prominently.

### On-page SEO and information architecture — 72/100 provisional

**What works:** The navigation and sitemap reveal discoverable product, treatment, ingredient, education, company and team sections. The sampled page titles are descriptive (for example, “Personalised Skincare - Dermatica”, “Skin Treatments - Your Personalised Treatments For Skin Concerns - Dermatica” and “Retinal - Dermatica”). Category pages link into relevant treatment pathways.

**Findings**
- **High — Own the comparison-intent journey.** The sampled search results surface independent comparisons for “Dermatica vs Skin + Me” and personalised-skincare alternatives, while the supplied sitemap does not list a first-party comparison page. Create a balanced, maintained comparison/choice hub and link to it from pricing/how-it-works and relevant FAQs. Include method, date, eligibility, price cadence, cancellation and limits; substantiate every competitor statement and avoid disparagement. **Verify:** page is indexable, internally linked, satisfies comparison intent and receives non-brand impressions in GSC.
- **Medium — Make subscription total-cost semantics unmistakable.** Text extraction repeatedly renders “First month £24.99 £2.90” without preserving strike-through or label semantics. This may be a parser/layout artifact. Visually test desktop/mobile and screen-reader output. Make introductory price, standard renewal, interval, shipping/eligibility and cancellation terms explicit beside the CTA. **Verify:** the first-view content has one unambiguous reading and matches checkout.
- **Medium — Tighten treatment-to-ingredient-to-product pathways.** Ensure each condition page offers a concise “how assessment works / likely ingredient options / what happens next / safety and timeline” answer, with links to ingredient explainers and the consultation CTA. Do not prescribe a specific ingredient without clinician review.
- **Low — Review search snippets and metadata at source.** Current rendered titles are usable but exact meta descriptions, lengths, duplicates and canonical tags were unavailable. Use the attached candidate metadata only after confirming source tags and reviewing character/brand constraints.

### Schema / structured data — 50/100 (unverified)

No JSON-LD, microdata or RDFa was exposed by the rendered-text tool, so this audit cannot say that markup is missing or invalid. Inspect raw HTML and validate only verified facts. Recommended checks: Organization/WebSite, Product (for standalone retail PDPs, with accurate offer/availability/review data), BreadcrumbList and Article/author on SkinLab. Prescription treatment pages should not be misrepresented as retail products. Avoid injecting review aggregate markup unless the visible first-party page and Google eligibility requirements support it. **Verify:** Schema.org validator and Google Rich Results Test; reconcile structured values against visible content and current product feeds.

### Performance / Core Web Vitals — 50/100 (unmeasured)

No lab or field data was available; do not treat this score as a failing CWV assessment. Pages expose multiple hero, product, before/after and testimonial images, making image priority, responsive sizing and lazy-loading important to test. Run PSI mobile/desktop on homepage, `/treatments`, one treatment landing, one PDP and a SkinLab article; supplement with CrUX/GSC field data where available. Record LCP, INP and CLS at the 75th percentile. **Targets:** LCP ≤2.5s, INP ≤200ms, CLS ≤0.1. If the hero is the LCP element, ensure it is responsive, sized correctly and not lazy-loaded; reserve layout space and defer non-critical widgets only after checking visual stability and consent behavior.

### AI search / agentic readiness — 65/100 provisional

WebSearch spot checks surfaced Dermatica's own homepage, product/ingredient material and SkinLab content for relevant brand/category queries. This indicates discoverable, extractable content in the search tool; it is **not** an assistant citation share or direct model test. The `llms.txt` and AI manifest paths could not be fetched, so their existence/status is unknown. No bot-specific robots analysis or Lighthouse Agentic Browsing run was possible.

**Search & Entity Grounding Check (WebSearch Proxy), 10 Dec 2026:**

| Query tested | Brand/site appeared in results? | Site URL/result observed | Note |
|---|---|---|---|
| `site:dermatica.co.uk Dermatika UK dermatica skincare tretinoin products` | Yes | Ingredients and SkinLab URLs | Site content surfaced; query included a misspelling. |
| `Dermatica reviews UK dermatologist personalised skincare subscription` | Yes | Trustpilot result and site/brand references | Third-party review content is not first-party sentiment measurement. |
| `best online dermatology prescription skincare UK Skin + Me Dermatica personalised skincare` | Yes | Treatment page / brand material alongside comparison sources | Category and competitor co-visibility; no rank or citation-share claim. |
| `site:dermatica.co.uk sitemap dermatica products treatments skinlab` | Yes | Homepage and SkinLab content | Indexed content surfaced; not a crawl/indexation completeness test. |
| `Klira personalised prescription skincare UK dermatologist treatment` | Dermatica not the focus | Klira results | Competitor/entity visibility check; not evidence of Dermatica ranking loss. |
| `Dermatica personalised skincare acne online consultation UK comparison Skin + Me SEO` | Yes | Dermatica vs Skin + Me comparison material | Third-party comparison surfaced; first-party comparison opportunity. |

**Entity consistency:** Name observed consistently as Dermatica / Dermatica.co.uk in supplied site and review/search results. The About page says founded in 2018 and identifies Dwayne D’Souza as founder; clinician bios provide credentials and profile URLs. Confirm legal/dispensing entity, service-market boundaries and official social profiles against current first-party records before adding sameAs or organization schema. Recheck these six queries in 30 days using the same location, wording and search tool. This proxy cannot verify ChatGPT, Gemini, Claude or Perplexity answers.

### Images — 75/100 provisional

**What works:** Image descriptions identify the homepage model, before/after subjects and goals, product names, clinician portraits and use-case illustrations in the extracted text. Several sitemap-listed assets are WebP or mobile-specific.

**Findings**
- **Medium — Audit the actual `<img>`/responsive-image implementation.** The text extractor's labels do not prove meaningful alt text, correct `srcset`/sizes, width/height, compression or lazy-load behavior. Review template samples for hero, product, clinical profile and before/after image. Ensure decorative assets use empty alt; functional/result images have concise contextual alt; do not put unsupported clinical claims in alt text. **Verify:** screen-reader spot check and network waterfall at mobile viewport; measure image bytes and layout shift.
- **Low — Keep before/after evidence contextual.** Preserve treatment goal and duration with the visual, and make any variability/consent/representativeness caveat discoverable. Do not imply every user gets the shown outcome.

### Supplementary: SXO and trust

The consultation CTA is prominent in observed pages and the three-step service explanation reduces process uncertainty. Improve pre-conversion decision support by clarifying who reviews the consultation, what happens after submission, recurring price/interval, product-vs-prescription difference, and how to reach clinical support. A UK/US selector is visible in the team page navigation; check the market switch does not distract UK visitors or produce confusing mixed-market copy.

## Keyword opportunities (qualitative shortlist, not volume/rank data)

The following are topic/intent candidates derived from sampled site structure and WebSearch result inspection. **Search volume, keyword difficulty and current position were not measured**; no numeric estimates are supplied. Validate with GSC/keyword tools and actual SERPs before prioritizing.

| Query theme | Intent | Existing target / suggested page | Opportunity | Suggested action |
|---|---|---|---|---|
| personalised skincare UK | Commercial | Homepage | High | Make service, assessment and ongoing price model explicit in title/H1/snippet. |
| online dermatologist skincare UK | Commercial | How it works / consultation | High | Explain clinical review and eligibility before CTA. |
| prescription skincare online UK | Commercial | Treatments hub | High | Build a clear service explainer and safety/assessment pathway. |
| Dermatica vs Skin + Me | Commercial comparison | New first-party comparison hub | High | Balanced side-by-side decision guide, maintained with dated sources. |
| Dermatica vs Klira | Commercial comparison | New comparison hub | Medium | Explain distinct service models without unsupported superiority claims. |
| Dermatica reviews | Navigational / commercial | Reviews page | High | Link independent reviews, explain how reviews are collected, show current verified proof. |
| online acne treatment UK dermatologist | Commercial | `/treatments/acne` | High | Improve clinical eligibility, treatment options and expected timeline. |
| online rosacea treatment UK | Commercial | `/treatments/rosacea` | Medium | Prominent suitability/when-to-see-GP answer and clinician review. |
| online melasma treatment UK | Commercial | `/treatments/melasma` | Medium | Address diagnosis, pregnancy cautions, timeline and evidence. |
| hyperpigmentation treatment UK | Commercial | `/treatments/hyperpigmentation` | High | Distinguish PIH/melasma and route to appropriate clinician assessment. |
| acne scars treatment UK | Commercial | `/treatments/acne-scars` | Medium | Clarify pigment marks vs textural scars and realistic modalities. |
| tretinoin online prescription UK | Commercial / safety | Tretinoin ingredient + consultation | High | Detailed eligibility/safety and prescription assessment explanation. |
| adapalene for acne UK | Informational / commercial | Adapalene ingredient page | Medium | Clarify role, suitability, use and clinician-assessment boundary. |
| retinal vs retinol UK | Informational / commercial | SkinLab comparison article | Medium | Keep educational comparison evidence-backed and connect relevant products. |
| retinal vs tretinoin | Informational / commercial | SkinLab guide | Medium | Explain OTC vs prescription and clinical assessment; no blanket “best” claim. |
| how long does tretinoin take to work | Informational | SkinLab treatment timeline | High | Condition-specific timeline, variability and when to check in. |
| tretinoin side effects and irritation | Informational | SkinLab safety guide | High | Clinically reviewed answer with escalation path. |
| can you use tretinoin while pregnant or breastfeeding | Informational / safety | Ingredient and FAQ pages | High | Clear, clinically reviewed answer linked from relevant pages. |
| Dermatica subscription cost / cancellation | Transactional | Pricing + FAQ | High | State recurring cadence, standard price, offer rules, pause/cancel steps. |
| skincare routine for retinoids | Informational | SkinLab / product routine | Medium | Clinician-reviewed routine with sunscreen and interaction cautions. |

## Questions and answer gaps

These are inferred question opportunities, not live Google People Also Ask observations. Confirm with GSC, support-ticket themes and live SERP/PAA data.

| Question | Existing coverage observed? | Suggested format / target |
|---|---|---|
| How does an online skincare consultation work? | Yes, `/how-it-works`; improve answer extraction | 3–5 step answer + consultation FAQ. |
| How much does Dermatica cost after the first month? | Price values are visible, but the extracted ordering is ambiguous | Pricing block / FAQ with billing frequency, offer eligibility and renewal price. |
| How long does a personalised treatment take to work? | Partial; homepage and condition pages may have different ranges | Condition-specific timeline table with caveats and review points. |
| Is tretinoin safe during pregnancy or breastfeeding? | Safety language appears in sampled SkinLab/PDP content | Consistent short answer reviewed by clinician; link from every retinoid entry point. |
| Can I stop, pause or change my subscription? | Search-exposed page copy says pause/reschedule/cancel, but not fully checked | Plain-language account steps, cut-off timing and support link. |
| Who reviews my photos and what happens if treatment is unsuitable? | About/how-it-works describe a dermatology team; exact workflow not validated | Consultation eligibility/decision FAQ. |
| What is the difference between Dermatica and Skin + Me? | Third-party comparisons surfaced; no first-party comparison in observed sitemap | Balanced first-party comparison page. |

## Competitor snapshot and content gap matrix

Competitors were selected from WebSearch results for UK personalised-prescription skincare and comparison queries; this is a directional snapshot, not a full SERP-overlap study.

| Brand | Search-visible proposition | Content implications for Dermatica |
|---|---|---|
| Skin + Me (`skinandme.com`) | Official result presents dermatologist-designed personalised treatment, online consultation and monthly delivery; third-party comparisons explicitly compare its service with Dermatica. | Make differences and similarities easy to evaluate with a transparent, dated first-party comparison page. Source: [official Skin + Me page](https://www.skinandme.com/lp/designedbydermatologists), [comparison result](https://cityskinclinic.com/personalised-skincare-services/). |
| Klira (`klira.skin`) | Search-visible proposition focuses on a bespoke prescription formula and a named dermatology-led model; public product pages describe its offer and process. | Differentiate by verified service facts (assessment, follow-up, product range and pricing) rather than unsupported “best/cheapest” claims. Source: [Klira Special](https://klira.skin/products/the-klira-special-annual/), [comparison result](https://theskinadvisor.co.uk/compare). |

| Gap | Gap type | Priority | Recommended format |
|---|---|---|---|
| First-party Dermatica vs Skin + Me / Klira decision content | Missing comparison | High | Maintained comparison hub with dated, sourced factual table and “who may prefer what” caveat. |
| Offer, billing cadence and renewal details close to consultation CTA | Thin conversion coverage / ambiguity to visually verify | High | Pricing explainer and concise FAQ block. |
| Consistent condition-specific outcomes and timeframes | Thin coverage | Medium | Treatment timeline pages/sections with ranges and variability. |
| Medical review, eligibility and escalation route | Missing proof / inconsistent prominence | Medium | Reusable clinician-approved eligibility and support explainer. |
| Clinician-reviewed evidence index | Missing proof | Medium | References/methodology pages connected to claims. |
| Accessibility/performance evidence for product and before/after imagery | Missing proof | Low | Image QA and accessible result gallery standards. |

## Top copy/paste-ready recommendations

Full working drafts are in `fixes/`.

1. **Homepage title candidate:** `Personalised Skincare, Prescribed for Your Skin | Dermatica` — deploy only after checking character limits, exact proposition and current title tag.
2. **Homepage description candidate:** “Get personalised skincare reviewed by our dermatology team. Complete an online consultation, then receive treatment and ongoing support tailored to your skin goals.” — confirm current wording and offer/country rules before publishing.
3. **Comparison page outline:** “Dermatica vs Skin + Me: compare the consultation, clinical review, formula, delivery cadence, ongoing price and support. Suitability is assessed individually; the right option depends on your skin and clinical needs.” — require legal/clinical review and sourced competitor facts before publishing.
4. **Pricing block:** state introductory price and eligibility; standard renewal amount; billing interval; delivery charge; subscription/pause/cancel rules; and a link to full terms together in accessible text. Populate exact current terms from checkout, not this audit.

## Sources reviewed

**First-party:** [Homepage](https://www.dermatica.co.uk/), [robots.txt](https://www.dermatica.co.uk/robots.txt), [sitemap index](https://www.dermatica.co.uk/sitemap.xml), [treatments](https://www.dermatica.co.uk/treatments), [ingredients](https://www.dermatica.co.uk/ingredients), [About](https://www.dermatica.co.uk/about-us), [How it works](https://www.dermatica.co.uk/how-it-works), [Meet the team](https://www.dermatica.co.uk/meet-the-team), [Retinal PDP](https://www.dermatica.co.uk/shop/retinal), and accessible sitemap children for products, treatments, ingredients and other pages.

**Search/market context:** [Skin + Me official page](https://www.skinandme.com/lp/designedbydermatologists), [Dermatica review listing](https://www.trustpilot.com/review/dermatica.co.uk), [UK personalised-skincare comparison](https://cityskinclinic.com/personalised-skincare-services/), [Klira product page](https://klira.skin/products/the-klira-special-annual/), [Klira comparison result](https://theskinadvisor.co.uk/compare). Third-party content is treated as unverified context; no competitor claim is reproduced as a fact about Dermatica.

## Recheck

Re-run a bounded crawl and raw-source/technical validation after fixes; compare GSC query/page impressions against this baseline; run PSI mobile/desktop and field CrUX where available; validate visible prices against checkout; test schema; and repeat the six WebSearch proxy queries in 30 days (9 Jan 2027). See `ACTION-PLAN.md` for owners, acceptance checks and sequencing.
