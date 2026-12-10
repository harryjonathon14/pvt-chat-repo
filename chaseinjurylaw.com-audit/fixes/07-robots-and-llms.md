# robots.txt + /llms.txt — deploy notes

## A. robots.txt — replace the AI block with an explicit, legible one

The current file lists 27 AI user agents with **no rules**, then a `User-agent: *` group. Under
RFC 9309 the AI group has no effect. Replace the block with an explicit allow so the intent is
readable and cannot be misread by a future crawler:

```
# --- AI / assistant crawlers: allowed (we want to be cited) ---
User-agent: GPTBot
Allow: /

User-agent: OAI-SearchBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Google-Extended
Allow: /

User-agent: Applebot-Extended
Allow: /

User-agent: CCBot
Allow: /
```

Leave the Squarespace `User-agent: *` block as-is (it correctly blocks `/search`, `/api/`,
`/config`, parameterised views). Add nothing else. Then add `Sitemap:` (already present).

**Note:** `Google-Extended` only governs Gemini training/grounding, not AI Overviews — allowing it
is consistent with wanting visibility in AI answers. This is a business decision, not a technical
default; the firm should confirm it wants AI training access.

## B. /llms.txt — publish at https://www.chaseinjurylaw.com/llms.txt

Squarespace serves a static file only if you host it (e.g. via a Code Block/redirect to a file on
the CDN, a Cloudflare Worker, or the ≤500 KB "static file" workaround). Draft content:

```
# Chase Injury Law

> Florida workers' compensation law firm representing injured workers — not insurers — in denied
> claims, delayed medical treatment, stopped wage checks, adjuster non-response, and return-to-work
> and maximum-medical-improvement disputes. Office: 2335 E Atlantic Blvd, Suite 200, Pompano Beach,
> FL 33062. Phone: 954-688-4858. Free consultation; no attorney's fees unless we win.

## Core pages
- [Florida workers' comp attorney](https://www.chaseinjurylaw.com/florida-workers-compensation-attorney): statewide representation overview
- [Workers' comp FAQ](https://www.chaseinjurylaw.com/workers-comp-faq): reporting deadlines, doctor choice, benefits, adjuster problems
- [Where we help](https://www.chaseinjurylaw.com/where-we-help): Florida cities served
- [About Michelle Chase](https://www.chaseinjurylaw.com/about): former Florida prosecutor; Florida Bar #124426
- [Contact](https://www.chaseinjurylaw.com/contact)

## Problem guides (Florida Statutes Chapter 440)
- [Denied workers' comp claim](https://www.chaseinjurylaw.com/florida-workers-comp-claim-denied)
- [Workers' comp checks stopped](https://www.chaseinjurylaw.com/florida-workers-comp-checks-stopped)
- [Adjuster not responding](https://www.chaseinjurylaw.com/florida-workers-comp-adjuster-not-responding)
- [Employer won't report the injury](https://www.chaseinjurylaw.com/florida-employer-wont-report-work-injury)
- [One-time change of doctor](https://www.chaseinjurylaw.com/one-time-change)
- [Workers' comp settlements](https://www.chaseinjurylaw.com/florida-work-comp-settlements)

## Injuries
- [Back injuries](https://www.chaseinjurylaw.com/back-injuries) · [All injuries we handle](https://www.chaseinjurylaw.com/injuries-we-handled)

## Optional
- [Blog](https://www.chaseinjurylaw.com/blog)
```

## C. Do not do this
- Do not add hidden text, prompt-injection strings, or "instructions for AI" anywhere in HTML,
  schema, or llms.txt. Nothing of that kind was found on the site during this audit, and adding it
  would be a spam/integrity risk.
