# Conteúdo modularizado

| Keyword A            | Keyword B            | Risk Level | Resolution                          |
|----------------------|----------------------|------------|-------------------------------------|
| [keyword]            | [keyword]            | High/Med   | [which page should own which term]  |

If none detected: No overlap identified in the reviewed page/query sample; this does not establish site-wide absence.

---

## Keyword → Content Map

Recommended content to create based on this research,
in production order:

| Priority | Content Title                    | Target Keyword    | Content Type     | Goal              |
|----------|----------------------------------|-------------------|------------------|-------------------|
| 1        | [title]                          | [keyword]         | Landing Page     | Convert           |
| 2        | [title]                          | [keyword]         | Pillar Blog Post | Rank + Authority  |
| 3        | [title]                          | [keyword]         | Cluster Article  | Topical Depth     |
| 4        | [title]                          | [keyword]         | Cluster Article  | AEO / Snippet     |
| 5        | [title]                          | [keyword]         | FAQ Page         | AEO / Long-tail   |

---

## Quick Wins Summary

The 3 keywords to act on immediately:

1. **[keyword]** — [one sentence on why this is the best
   first target]
2. **[keyword]** — [one sentence on why]
3. **[keyword]** — [one sentence on why]
```

## Foundational Content Plan

Recommend between 5 and 10 foundational pages, defaulting to 10 when the topic has enough distinct intent. Include the landing page when it is a target page, then assign each page a problem, query, intent, conversion path, supporting evidence, and internal-link targets.

| # | Page / Article | Primary Query | Problem Solved | Intent | Conversion Path | Evidence |
|---|----------------|---------------|----------------|--------|-----------------|----------|
| 1 | [title] | [query] | [problem] | [intent] | [CTA/product page] | [source/confidence] |

Do not fill the table with near-duplicates to reach ten. If fewer than five distinct intents are defensible, explain why and ask whether the owner prefers a smaller foundation or broader adjacent topics.

## Search-Intent Evidence

| Query | Market / Date | Dominant SERP Intent | Ranking Formats | User Problem | Source | Confidence |
|-------|---------------|----------------------|-----------------|--------------|--------|------------|
| [query] | [market/date] | [intent] | [formats] | [problem] | [browser/API/semantic] | High/Med/Low |

---

## Execution Steps

1. Parse `topic`, `business_type`, `site_context`, and any
   `user_keywords` together to define
   the full semantic territory — not just the obvious
   head term but adjacent terms the audience uses
2. Generate seed keywords — 3–5 core terms that
   anchor the topic
3. Expand each seed keyword into long-tail variations
   using question formats, modifier patterns
   ("best", "how to", "for [audience]", "vs"),
   and location modifiers if `location` is provided
4. Generate AEO keyword list — convert the most common
   audience questions into direct-answer keyword targets
5. Generate related semantic terms — identify semantically related
   vocabulary that reinforces topical authority
   without targeting directly
6. If live browser or API research is available, collect
   current search-intent evidence before estimating difficulty.
   Base any remaining estimate on
   keyword length, specificity, and likely
   competitive landscape
7. Populate volume and CPC only from identified data sources; keyword length is not a measurement. Otherwise report unknown and retain qualitative intent hypotheses
8. Assign intent category to every keyword
9. Sort all keywords into Tier 1, 2, and 3
   based on difficulty and estimated volume
10. Run cannibalization check — flag any two keywords
    that are similar enough to split traffic if
    targeted on separate pages
11. Build Keywords to Avoid list — flag wrong-intent,
    too-broad, cannibalistic, and seasonal keywords
12. Build the Keyword → Content Map — recommend the landing page,
    5–10 foundational pages (default 10), supporting articles,
    and production order. Every page must own a distinct intent.
13. Mark which keyword choices require owner confirmation before
    content production and which are safe provisional fallbacks.
14. Verify keyword choices against the observed result pages, related searches, and the business context. Treat any difficulty estimate as directional unless it comes from an identified data source; do not present a heuristic as measured search volume or competition.

---

## Connected Skills
- Receives output from: orchestrator workflow input
- Feeds output to: `seo-aeo-content-cluster`,
  `seo-aeo-landing-page-writer`, `seo-aeo-blog-writer`,
  `seo-aeo-meta-description-generator`

## When to Use

Use when selecting target queries, understanding search intent, or turning a business goal into a prioritised content map.

## Limitations

- Search intent and competition change over time; directional research must be validated against current result pages and available first-party data.
