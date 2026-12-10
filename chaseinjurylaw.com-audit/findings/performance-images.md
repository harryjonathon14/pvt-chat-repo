# Performance, Core Web Vitals & Images — chaseinjurylaw.com

## Performance score (estimated): 55/100 — NOT MEASURED
## Images score: 70/100

> **Honesty note.** PageSpeed Insights / Lighthouse / CrUX could not be reached from the audit
> environment (the API returned an error and no Chromium + network path was available for a lab
> run). Everything below is a **risk assessment derived from observed page weight, template
> behaviour and third-party scripts** — not a CWV field measurement. Treat it as a hypothesis to
> verify with PSI on the exact URLs in the recheck plan. No LCP/INP/CLS number is claimed.

## Observed evidence

| Signal | Observation | Implication |
|---|---|---|
| HTML weight | `/` 144,596 B **gzip**; `/chase-injury-law` 129,599 B; `/contact` 126,744 B; `/thankyou` 122,590 B | Squarespace template DOM is heavy and page-independent. Expect ~2,000+ DOM nodes; mobile TBT/INP risk. |
| Hero media | Homepage contains a video block ("Play video") plus a 2500w portrait PNG (`format=2500w`) | Video + oversized raster in the LCP region is the classic mobile LCP killer. |
| Fonts | Lato (400/700 + italics), Poppins (400/700 + italics), Lora (500 italic) — each with latin, latin-ext, devanagari, vietnamese, cyrillic subsets preloaded via CSS `@font-face` | 3 families × multiple weights × multiple script subsets = significant font payload for an English-only Florida site. |
| Third-party JS | Clio Grow chat widget on every page (language switcher, intake categories) | Blocking/async JS, cookie surface, CLS from the chat launcher, INP contention on mobile. |
| Images | Squarespace CDN with `?format=` width parameters in use (good); `og:image` is a **733 KB** PNG (1881×836) served over **http://** | Social card weight is fine for social but the protocol is wrong; in-page images need explicit width/height to avoid CLS. |
| Caching | HTML: `Expires: Thu, 01 Jan 1970` (no-cache), CDN `Age` header present | Normal for Squarespace; HTML is not edge-cached long — TTFB depends on origin. |
| Protocol/preconnect | CDN on `images.squarespace-cdn.com` / `static1.squarespace.com` | Preconnect/dns-prefetch for these hosts plus the Clio domain would help. |

## Findings

### P1. Hero video + 2500w portrait on mobile (High risk)
Remove the autoplay video on the homepage for mobile (`(max-width: 767px)`), keep a poster
image, and request the portrait at `format=1000w` (Squarespace serves WebP automatically for
supported browsers via the `format` param). Expected effect: LCP improves by the size of one
video manifest + one 2500px image.

### P2. Chat widget loaded before content is useful (Medium)
Clio Grow's launcher should be deferred until after first interaction or idle. Squarespace allows
injecting code sitewide — wrap the widget in an `IntersectionObserver`/`requestIdleCallback` or
replace the embed with a click-to-load placeholder. This also removes a third-party cookie from
being set before consent (there is no cookie banner — `isCookieBannerEnabled: false`).

### P3. Font subsetting is wasteful (Low)
Latin-only serving would cut ~60% of font requests. Squarespace's typekit-less font delivery can
drop `devanagari`, `vietnamese`, `cyrillic` and the unused italic weights.

### P4. Images: alt text is inconsistent (Medium)
- Good: hero portrait and section images carry descriptive alts
  ("Michelle Chase, Florida workers' compensation attorney", "Michelle Chase speaking with a client").
- Bad: the text-extraction layer reports **`<Base64-Image-Removed>`** on `/about`, the city page
  and `/contact` hero images — Squarespace image blocks are being inlined as base64 data URIs in
  some placements. Base64 images cannot be cached separately, cannot be lazy-loaded, and are
  invisible to Google Images. **Verify in view-source** (this may be an artefact of the extraction
  proxy rather than the live HTML — it is flagged, not asserted).
- Decorative map on `/where-we-help` has descriptive alt ("Decorative map illustration of Florida")
  — acceptable.

### P5. Social/OG assets
`og:image` = 733 KB PNG over **http://**. Serve the same asset over https and at 1200×630
(Squarespace image transform can do it). Also confirm `twitter:card` and `og:image:alt` exist.

## What to measure next (30-day recheck)
1. PSI mobile + desktop for `/`, `/pompano-beach-workers-comp-lawyer`, `/back-injuries`,
   `/contact`, `/workers-comp-faq`.
2. CrUX (if the origin has enough traffic — a site this young likely has none; use
   PSI lab data only and say so).
3. GSC → Core Web Vitals → mobile URL groups.
