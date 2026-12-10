# Technical SEO findings — Dermatica.co.uk

**Coverage:** Manual public-page/sitemap sample; no full crawl, raw HTML, response headers, browser or authenticated tools. Do not interpret unmeasured checks as passes or failures.

## Observed
- `robots.txt` fetched and declares `https://www.dermatica.co.uk/sitemap.xml`.
- Sitemap index lists child maps for products, ingredients, treatments, other pages and SkinLab posts.
- Four child maps were fetched; 42 URL entries observed, not deduplicated. SkinLab post map fetch failed.
- Seven substantive page samples were reviewed via rendered text.

## Findings
1. **Medium — Complete sitemap/crawl validation.** Validate all five sitemap children, then crawl and reconcile URL inventory with status, canonical, robots, internal links and GSC. The unavailable blog map is not proof of an error.
2. **Medium — Raw/rendered parity.** Confirm title, canonical, robots, H1 and primary copy in raw HTML and rendered DOM on homepage, treatment, ingredient, product and SkinLab templates.
3. **Low — Regional URL/indexation.** Verify UK/US market switch behavior and regional canonicals/hreflang where applicable. A market selector alone does not establish a defect.

## Not measured
TLS, security headers, redirects, status codes, JS rendering, structured data, mobile, accessibility, robots path rules, IndexNow, crawl depth/orphans, GSC and field CWV. Prioritize a repeatable crawler/browser baseline before assigning technical failures.
