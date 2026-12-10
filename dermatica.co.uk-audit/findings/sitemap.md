# Sitemap inventory notes

- `robots.txt` points to `https://www.dermatica.co.uk/sitemap.xml`.
- Sitemap index lists 5 child sitemap files.
- Four were readable in this audit: product (13 entries), treatment (8), other (16), ingredient (5) = 42 entries, not deduplicated.
- The SkinLab post sitemap fetch failed. This does not prove it is absent or broken.
- These are sitemap entries, not crawled-page counts. No full crawl or indexability validation was performed.

**Next:** fetch all children through a reliable crawler; deduplicate normalized canonical URLs; check status, robots, canonical and internal discovery; compare with GSC coverage and sitemap lastmod values.
