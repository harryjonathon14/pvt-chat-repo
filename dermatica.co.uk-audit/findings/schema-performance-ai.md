# Schema, performance and AI-readiness findings

## Schema — unverified
Rendered text did not expose JSON-LD, Microdata or RDFa. This is not proof that schema is absent. Inspect raw HTML, then validate appropriate Organization/WebSite, BreadcrumbList, Article/author and retail Product data against visible, current facts. Do not mark prescription-treatment pages as ordinary retail products or add unsupported aggregate reviews. Verify with Schema.org and Google Rich Results Test.

## Performance — unmeasured
No Lighthouse, PSI or CrUX results were collected. Run mobile/desktop measurements on homepage, treatment hub, one treatment landing, a product PDP and a SkinLab article. Measure LCP, INP and CLS; thresholds: LCP ≤2.5s, INP ≤200ms, CLS ≤0.1 at the 75th percentile. Inspect hero-image priority, responsive image selection, dimensions, third-party widgets and layout stability.

## AI / agentic readiness — partial
WebSearch surfaced official site pages for relevant brand/category searches. This indicates search-result discovery only, not direct assistant citation share. `llms.txt` and AI manifest fetches failed, so their existence/status is unknown. No crawler-specific robots review or Lighthouse Agentic Browsing test was possible. Verify crawler policy and agent accessibility after raw/browser access is available.
