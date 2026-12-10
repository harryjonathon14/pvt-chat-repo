# Dermatica.co.uk SEO Action Plan

**Baseline date:** 10 Dec 2026  
**30-day recheck:** 9 Jan 2027  
**Important:** No confirmed critical issue was found in the limited rendered-text sample. The highest priority is to resolve measurement gaps before making code changes based on assumptions.

## Quick wins (Days 1–7)

### 1. Verify all pricing/offer displays and subscription wording
- **Priority:** High
- **Surface:** Codebase/CMS
- **Effort:** Low
- **Unblocks / Depends on:** Current checkout, offer eligibility, delivery fees and approved subscription terms.
- **Action:** Check every consultation CTA on desktop and mobile. Label introductory price, recurring price, interval, delivery charges, eligibility and pause/cancel rules in visible, accessible text. The current extract's `£24.99` / `£2.90` order may be a text-parser artifact; inspect the actual interface before editing.
- **Verify / Falsify:** Read the page visually and with a screen reader, then compare every term with checkout and terms. Close only if all are explicit and consistent.
- **Leading indicator:** Fewer pricing-related pre-sale questions; consultation starts progress to completion.

### 2. Complete sitemap inventory and technical baseline
- **Priority:** High
- **Surface:** Codebase/CMS
- **Effort:** Medium
- **Unblocks / Depends on:** Full crawl/HTTP access; GSC access if available.
- **Action:** Validate all five sitemap children, including the unavailable SkinLab posts map, and crawl the canonical site within a bounded page/time budget. Reconcile sitemap URLs against status, canonical, robots, internal discovery and GSC.
- **Verify / Falsify:** Record crawl completeness, errors and sampled URLs. Confirm submitted pages are intended, canonical, indexable and successful. Do not treat the failed fetch in this audit as proof of a broken sitemap.
- **Leading indicator:** Known URL coverage and a reproducible prioritized technical issue list.

### 3. Add clear clinician-approved safety and process answers
- **Priority:** Medium
- **Surface:** Codebase/CMS
- **Effort:** Low–Medium
- **Unblocks / Depends on:** Clinical review and current service workflow.
- **Action:** Add/reuse an answer block on relevant treatment, product and consultation entry pages: who reviews submissions, suitability, expected early effects, support/escalation and links to detailed safety guidance.
- **Verify / Falsify:** Clinical reviewer approves; findability check confirms block is visible and linked from each relevant entry page.
- **Leading indicator:** Better engagement with treatment/support content; reduced repeated eligibility questions.

### 4. Confirm search metadata and crawl directives from source
- **Priority:** Medium
- **Surface:** Codebase/CMS
- **Effort:** Low
- **Unblocks / Depends on:** Raw HTML and rendered DOM for key templates.
- **Action:** Export current titles, descriptions, canonicals and robots tags. Use `fixes/01-metadata-recommendations.csv` as a draft only; current meta descriptions were not exposed in this audit.
- **Verify / Falsify:** Check for duplicate/truncated metadata and raw/rendered conflict before changing any values.
- **Leading indicator:** More relevant non-brand snippets and stable canonical/indexable URL coverage.

## Strategic investments (Weeks 2–8)

### 5. Publish an evidence-led first-party comparison guide
- **Priority:** High
- **Surface:** Codebase/CMS
- **Effort:** Medium
- **Unblocks / Depends on:** Dated verified competitor facts, clinical/legal review and internal-link placement.
- **Action:** Create a balanced Dermatica vs Skin + Me / Klira guide. Compare assessment, clinical review, treatment format, delivery cadence, current price and terms, support and suitability. Date every comparison and cite sources; avoid superiority claims.
- **Verify / Falsify:** Page is indexable, internally linked from pricing/how-it-works and relevant FAQs, and genuinely answers comparison intent. Confirm each competitor statement against an official/current source.
- **Leading indicator:** Non-brand comparison impressions/clicks in GSC and qualified consultation journeys.

### 6. Improve clinical trust and evidence provenance
- **Priority:** High
- **Surface:** Codebase/CMS
- **Effort:** Medium
- **Unblocks / Depends on:** Clinician/editor, approved evidence inventory and review cadence.
- **Action:** Add named qualified review and date, citations near health/efficacy claims, a methodology note for user studies, and consistent condition-specific timeline/suitability guidance.
- **Verify / Falsify:** Audit a representative 10-page sample. Each material claim must be supported by a relevant source or clearly attributed expert; distinguish clinical evidence, user reports and marketing copy.
- **Leading indicator:** Better engagement and organic visibility on treatment/ingredient pages; fewer content trust gaps.

### 7. Measure CWV and image delivery on representative templates
- **Priority:** Medium
- **Surface:** Codebase/CMS
- **Effort:** Medium
- **Unblocks / Depends on:** PSI/Lighthouse/CrUX access and representative URLs.
- **Action:** Measure homepage, treatment hub, one treatment landing, one PDP and a SkinLab article. Review LCP image selection, sizes, compression, loading priority, dimensions, third-party widgets and layout shifts.
- **Verify / Falsify:** Record lab and field data separately; target 75th percentile LCP ≤2.5s, INP ≤200ms, CLS ≤0.1. Re-test after fixes.
- **Leading indicator:** Improvements in mobile lab diagnostics followed by field CWV status when sample thresholds permit.

### 8. Audit structured data and AI/agent discovery after source access
- **Priority:** Medium
- **Surface:** Codebase/CMS
- **Effort:** Medium
- **Unblocks / Depends on:** Raw source, verified legal/entity/product facts, and brand crawler policy.
- **Action:** Inspect existing JSON-LD before adding anything. Check Organization/WebSite, retail Product, BreadcrumbList and Article/author where appropriate. Test robots directives, `llms.txt` status and agentic navigation; neither file was confirmed absent in this audit.
- **Verify / Falsify:** Validate schema against visible current facts and eligibility; check crawler responses; run a browser-agent accessibility-tree check on core pages.
- **Leading indicator:** Eligible rich-result coverage and successful discovery of service, price, safety and consultation answers without unsupported markup.

## 30-day recheck protocol — 9 Jan 2027

1. Repeat a bounded crawl and validate all five sitemap children; compare crawl, sitemap, canonical and GSC URL sets.
2. Recheck raw/rendered parity, response status, redirects/TLS, headers, canonicals, robots and structured data on representative templates.
3. Run PSI mobile/desktop and compare CrUX/GSC field CWV if available: LCP ≤2.5s, INP ≤200ms, CLS ≤0.1.
4. Verify pricing/offer and subscription terms on live checkout; check accessible reading order and market-specific copy.
5. Re-run the same six WebSearch proxy queries documented in `FULL-AUDIT-REPORT.md`; this is not a substitute for direct assistant testing.
6. In GSC, compare impressions/clicks for brand, acne, rosacea, melasma, tretinoin, subscription and comparison themes to the previous 28 days and (if available) year-on-year. Do not attribute changes to one edit without controlling for seasonality and Google updates.
7. Validate copy and schema changes with clinical/legal review and applicable search rich-result tools.

**Success thresholds:** no unintended sitemap/indexability errors on priority URLs; each deployed price statement matches checkout; all high-priority medical claims have validated provenance; target CWV thresholds are met in field data where available; comparison content earns relevant non-brand impressions without unsupported claims.
