# Conteúdo modularizado


### Evergreen Indicators
Some content remains relevant regardless of age. Flag content as evergreen if:
- It covers fundamental concepts that do not change (basic mathematics and stable foundational concepts; legal definitions can change by jurisdiction/date)
- It is clearly labeled as a reference/guide for lasting concepts
- It does not contain time-dependent claims ("the latest", "currently", "in 2024")

---

## Topical Authority Assessment

### What It Is
Topical authority measures whether a site comprehensively covers a topic rather than touching on it superficially. AI platforms prefer citing sites that are recognized authorities on their topics.

### How to Assess
1. **Content breadth**: Does the site have multiple pages covering different aspects of its core topic?
2. **Content depth**: Do individual pages go deep into subtopics?
3. **Topic clustering**: Are pages organized into logical groups with internal linking?
4. **Content gaps**: Are there obvious subtopics that the site should cover but does not?
5. **Competitor comparison**: Do competitors cover subtopics that this site misses?

### Scoring

| Level | Description | Score Impact |
|---|---|---|
| Authority | 20+ pages covering topic comprehensively, strong clustering | +10 bonus |
| Developing | 10-20 pages with some clustering | +5 bonus |
| Emerging | 5-10 pages on topic, limited clustering | +0 |
| Thin | < 5 pages, no clustering | -5 penalty |

---

## Overall Scoring (0-100)

### Score Composition
| Component | Weight | Max Points |
|---|---|---|
| Experience | 25% | 25 |
| Expertise | 25% | 25 |
| Authoritativeness | 25% | 25 |
| Trustworthiness | 25% | 25 |
| **Subtotal** | | **100** |
| Topical Authority Modifier | | +10 to -5 |
| **Final Score** | | **Capped at 100** |

### Score Interpretation
- **85-100**: Exceptional — strong AI citation candidate across platforms
- **70-84**: Good — solid foundation, specific improvements will increase citability
- **55-69**: Average — multiple E-E-A-T gaps reducing AI visibility
- **40-54**: Below Average — significant content quality and trust issues
- **0-39**: Poor — fundamental content strategy overhaul needed

---

## Output Format

Generate **GEO-CONTENT-ANALYSIS.md** with:

```markdown
# GEO Content Quality & E-E-A-T Analysis — [Domain]
Date: [Date]

## Content Score: XX/100

## E-E-A-T Breakdown
| Dimension | Score | Key Finding |
|---|---|---|
| Experience | XX/25 | [One-line summary] |
| Expertise | XX/25 | [One-line summary] |
| Authoritativeness | XX/25 | [One-line summary] |
| Trustworthiness | XX/25 | [One-line summary] |

## Topical Authority Modifier: [+10 to -5]

## Pages Analyzed
| Page | Word Count | Readability | Heading Structure | Citability Rating |
|---|---|---|---|---|
| [URL] | [Count] | [Score] | [Pass/Warn/Fail] | [High/Medium/Low] |

## E-E-A-T Detailed Findings

### Experience
[Specific passages and pages with strong/weak experience signals]

### Expertise
[Author credentials found, technical depth assessment, specific gaps]

### Authoritativeness
[External validation found, topical authority assessment, gaps]

### Trustworthiness
[Trust signals present/missing, accuracy concerns if any]

## Content Quality Issues
[Specific passages flagged with reasons and rewrite suggestions]

## AI Content Concerns
[Any low-quality AI content patterns detected, with specific examples]

## Freshness Assessment
| Page | Published | Last Updated | Status |
|---|---|---|---|
| [URL] | [Date] | [Date] | [Current/Stale/No Date] |

## Citability Assessment
### Most Citable Passages
[Top 5 passages that AI platforms are most likely to cite, with reasons]

### Least Citable Pages
[Pages with lowest citability, with specific improvement recommendations]

## Improvement Recommendations
### Quick Wins
[Specific content changes that can be made immediately]

### Content Gaps
[Topics the site should cover to strengthen topical authority]

### Author/E-E-A-T Improvements
[Specific steps to strengthen E-E-A-T signals]
```

## When to Use

- You need a Generative Engine Optimization task for a website: audit, citability, crawlers, schema, llms.txt, content, platform tuning, or client reporting.
- Run read-only analysis first; propose site changes before making any.

## Limitations

- Audits are read-only analysis; never publish, deploy, or modify the target site without explicit approval.
- Scores and citation likelihoods are heuristics, not guarantees from AI search platforms.
- Docs-only import: upstream scripts, agents, hooks, and schema templates are not bundled.

### Example

```bash
curl -s https://example.com/robots.txt
curl -s https://example.com/llms.txt
```

> Adapted from [zubair-trabzada/geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) (MIT); frontmatter, When to Use/Limitations, and safety boundaries added for upstream compliance. Docs-only import: upstream runtime helpers not bundled.

## Rubric boundaries

Readability, word counts, page totals and freshness age bands are editorial heuristics, not calibrated citation probabilities. Do not label AI authorship from style or generic phrasing alone. Credentials, first-person claims, screenshots and testimonials require corroboration; do not invent them to improve a score. Mark not-applicable rubric items and disclose denominator adjustments; lack of affiliate disclosure is not a defect when no affiliate relationship exists. Trust can outweigh the other dimensions, so equal weighting cannot prove quality or safety. Keep audit scope public and bounded; cite exact passages and original sources, record unavailable pages as unknown, and request publication authorization only when it is not already provided. No inferred score licenses medical/legal/financial assertions or guarantees rankings.
