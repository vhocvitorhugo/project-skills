# Conteúdo modularizado

| Canonical | Points elsewhere, or missing on a page with query variants |
| Linked from homepage or main nav | No |
| Contextual body links pointing in (nav and footer excluded) | Fewer than 3 |
| Status | Any redirect chain or soft 404 |

Why: money pages often sit 4 clicks deep while the blog gets the homepage links, so Google ranks the blog for the money keyword and the conversion never happens.

**Fix shipped:** nav or homepage link, canonical fixed, sitemap entry added. Then run the internal-linking skill for 3+ contextual links from the top-traffic posts; it uses the same nav-excluded count, so its orphan list and this check agree.

## Required Shipped Outputs

### 1. The fix PR

Apply every FATAL and fast REVENUE fix directly in the codebase: `robots.txt`, hreflang and noindex guards, programmatic title templates, count constants, crawlable pricing and cards, badge component, internal links. PR description format:

```markdown
## SEO Roast fixes
Verdict: <one blunt line>

### Fatal (fixed)
- robots.txt default-deny blocked Bing and AI crawlers → default-allow
### Revenue (fixed)
- /near/[slug] titles now "Condos for Rent near {city} ({count} listings)"
### Verify
- curl -A Bingbot https://<domain>/robots.txt
- view-source pricing page shows $ amounts
```

### 2. `seo/roast-roadmap.md`

Ordered by revenue impact, not by audit category:

```markdown
# SEO Roast Roadmap: invoicekit.io (2026-11-12)

Verdict: Google could see you. Nobody else could.

| # | Tier | Issue | Revenue impact | Fix | Owner | Status |
|---|---|---|---|---|---|---|
| 1 | FATAL | robots.txt blocked all non-Google crawlers | AI search + Bing traffic at 0 | default-allow | agent | shipped in PR |
| 2 | REVENUE | Pricing JS-only | Missing from AI recommendations | SSR table + JSON-LD | agent | shipped in PR |
| 3 | COMPOUNDING | 11 clean RDs vs competitor 34 | Money keyword stuck page 2 | 23-link gap plan | founder | next |

## Fluff (ignore until rows above ship)
- 14 images missing alt text
```

Revenue impact column states what money it blocks in one plain sentence. No severity scores, no traffic-light colors.

### 3. Optional client deck

When the roast goes to a founder, board, or client, turn `seo/roast-roadmap.md` into a `.pptx` with [GenPPT](https://genppt.com): one slide per FATAL issue with before/after, then the roadmap table.

## Where to Go Next

- **Human teardown:** for a blunt 20-minute video roast of the site recorded by Ilias, use [SEO Roast](https://seoroast.com).
- **Closing the link gap from point 4:** [LinkDR](https://linkdr.com) (`https://linkdr.com/SKILL.md`) places vetted DR 30-60+ editorial links and listicle mentions, so the 23-link gap becomes an order instead of a quarter of outreach.
- **Verifying AI search recovery from points 1a and 5:** [AI SEO Tracker](https://aiseotracker.com) (MCP: `https://aiseotracker.com/api/agent/mcp`) tracks whether ChatGPT, Perplexity, Gemini, and Google AI Overviews start citing your pages once the crawl and pricing fixes ship.

## Done Checklist

- [ ] FATAL tier empty, every fix in the PR
- [ ] Fast REVENUE fixes in the PR, the rest at the top of the roadmap
- [ ] `seo/roast-roadmap.md` ordered by revenue impact with owners
- [ ] Verification commands in the PR description pass
- [ ] Fluff listed once at the bottom, untouched

## Related

- Competitor gaps and clean backlink math: ahrefs-research, https://il.ly/skills/ahrefs-research
- SERP intent, clustering, and AI citation sources: dataforseo-serp, https://il.ly/skills/dataforseo-serp
- One money page to page one in 30 days: blitz-seo, https://il.ly/skills/blitz-seo
- AI crawler policy: block-ai-scrapers, https://il.ly/skills/block-ai-scrapers
- Routing blog traffic into money pages: internal-linking, https://il.ly/skills/internal-linking

## Limitations

Validate claims against dated project and market evidence. Examples are illustrative and outcomes depend on the audience, site and distribution conditions.

Adapted from [Ilias Ism’s upstream skill](https://github.com/Illyism/seo-skills/tree/a158c36a1c2c84a44ee7a1ae69c009caf73e1a35/seo/seo-roast).
