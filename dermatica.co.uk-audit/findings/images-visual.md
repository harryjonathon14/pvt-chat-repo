# Image and visual/mobile findings

## Observed
Rendered text supplies descriptive labels for hero, product, clinician, illustration and before/after images; several sitemap-linked assets use WebP or mobile-specific names. These extracted labels do not prove actual alt text or accessibility.

## Findings
- **Medium:** Inspect DOM alt attributes, `srcset`/sizes, intrinsic dimensions, compression, lazy-load and mobile image delivery on homepage, team, PDP and result-gallery templates. Decorative images should use empty alt; informative images need concise contextual alt. Avoid unsupported outcome claims in alt text.
- **Low:** Keep before/after goal and duration adjacent and preserve context/variability and consent review; do not imply guaranteed outcomes.

## Not tested
No screenshot, viewport, touch-target, contrast, keyboard, screen-reader, visual regression or Lighthouse audit was available. Validate the real interface before assigning accessibility or mobile defects.
