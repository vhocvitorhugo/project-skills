# Conteúdo modularizado

| Module | Code | Fits | Fields | Skill |
|---|---|---:|---:|---|
| Cloud and Observability Planning | - | Growth | 24 | `skills/observability-cloud-planning/SKILL.md` |

### Working categories

The 13 modules are grouped into the six working categories below. They are published flat at `skills/<slug>/`,
so this grouping is recorded in the catalog rather than in a directory level.

| Working category | Modules | Count |
|---|---|---:|
| Foundation & reference | `free-design-resources` | 1 |
| Brand design | `design-theme-guide`, `logo-image-design`, `brand-kit-print-collateral` | 3 |
| Visibility & listings | `business-website-setup`, `gbp-local-seo-intent`, `seo-directory-backlinks`, `linktree-link-hub` | 4 |
| Channels & content | `business-email-template`, `presentation-deck`, `social-media-setup` | 3 |
| Governance | `code-of-conduct` | 1 |
| Operations | `observability-cloud-planning` | 1 |

### Build order

| # | Module | Depends on |
|--:|---:|---|
| 1 | Free Design Resources | - |
| 2 | Design Theme Guide | Free Design Resources |
| 3 | Logo & Image Design | Design Theme Guide |
| 4 | Brand Kit & Print Collateral | Logo & Image Design |
| 5 | Business Website Setup | Design Theme Guide |
| 6 | GBP & Local SEO Intent | Business Website Setup |
| 7 | SEO Directories & Backlinks | GBP & Local SEO Intent |
| 8 | Link-in-Bio Hub | Business Website Setup |
| 9 | Business Email Templates | Brand Kit & Print Collateral |
| 10 | Presentation Deck | Logo & Image Design |
| 11 | Social Media Setup | Link-in-Bio Hub |
| 12 | Professional Code of Conduct | - |
| 13 | Cloud and Observability Planning | - |

### Overall brand flow

| # | Module | Records |
|--:|---:|---|
| 1 | Free Design Resources | the licensed inputs available |
| 2 | Design Theme Guide | the tokens every asset inherits |
| 3 | Logo & Image Design | the mark, its lockups and the rights |
| 4 | Brand Kit & Print Collateral | the printed items derived from the mark |
| 5 | Business Website Setup | the page register and its SEO fields |
| 6 | GBP & Local SEO Intent | the profile elements and the searches they match |
| 7 | SEO Directories & Backlinks | the citations that must agree on NAP |
| 8 | Link-in-Bio Hub | the destinations posts and bios point at |
| 9 | Business Email Templates | outbound mail and its deliverability records |
| 10 | Presentation Deck | the ten-slide story with sources and sensitivity |
| 11 | Social Media Setup | the channels and the posting plan |
| 12 | Professional Code of Conduct | the policy version and the acknowledgements |
| 13 | Cloud and Observability Planning | what is critical and what wakes a human |
| 14 | Overall Brand Flow | this router, `brand-growth-system-builder` |

Three read-only evidence files sit behind the catalog -
`../../references/free-design-resource-map.md`, `../../references/print-brand-kit-specs.md`
and `../../references/backlink-directory-master-list.md`. Load one only when the module that
needs it is the module being run.

## Rules Every Module Holds To

- One name, one spelling, one phone number, one address, everywhere - the NAP rule. Distinguish genuine inconsistencies from local address/phone formatting and separate real business locations.
- A design system is tokens first, components second, and never a one-off. If it is not
  written as a value, it is not part of the system.
- Contrast is a test, not an opinion. Normal text 4.5:1, qualifying large text 3:1; applicable non-text UI boundaries/states 3:1,
  per WCAG 2.2 AA - and the ratio gets recorded in the token file.
- A Google Business Profile is a completeness and accuracy problem before it is a keyword
  problem. Nobody can buy a better local rank.
- Never keyword-stuff the business name. Use the real name, and put the keywords in the
  description, the services and the posts.
- A directory link is worth nothing without a real listing. A fake listing is a liability.
- Never invent a business fact, a NAP value, a metric, a benchmark or a score.
- Selection, sign-off and legal conclusions stay with a human.

## Owner and Cadence

- Owner: whoever owns the brand and the website. Small businesses usually fold this into
  the founder or an operations lead.
- Cadence: the router runs per request. Each module reviews itself when the business
  changes - new location, new service, rebrand, headcount growth - not on a fixed date.

## Best Practices

- Start with the dependency that unlocks the requested downstream assets.
- Keep every recommendation tied to a confirmed business need.
- Run one module intake at a time and let that module own its artifacts.
- Keep unknown business facts unknown rather than filling them with plausible values.

## Limitations

- It routes work but does not create brand assets or operational records itself.
- It cannot guarantee rankings, directory approval, legal compliance, or platform availability.
- Local advertising, privacy, accessibility, and employment requirements need human review.
- The catalog is intentionally SME-focused and is not a full enterprise brand platform.

## Security & Safety Notes

- Do not request credentials, unpublished customer data, or unnecessary personal information.
- Treat domains, social accounts, DNS, analytics, and cloud resources as external systems that
  require explicit authorization before mutation.
- Never publish invented contact details, addresses, testimonials, metrics, or legal claims.
- Human approval is required before publishing, purchasing, changing DNS, or enabling services.

## Common Pitfalls

- Two modules look equally right - pick the one the others depend on, and say why.
- The user asks for everything at once - propose the first three, in the order above, and
  build those before the rest.
- The user has no logo yet but wants print collateral - route to `logo-image-design` first;
  letterhead without a mark is a rewrite later.
- GBP needs an address the business does not physically occupy - that is a service-area
  business, and the module records it as such. Never advise a virtual address for ranking.
- Social is requested before the website exists - acceptable for a launch page, but the
  module says the website is still the ranking asset.

## Related Skills

- [Module Catalog](https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md) - find other operational modules.
- @accounting-audit-system-builder - the 16-module accounting cycle this pack feeds.
- `@company-email-accounts` (operational pack) - the account register behind the email
  templates in `business-email-template`.
- `@asset-it-management` (operational pack) - holds the issued laptops, cards and devices
  that carry the brand kit.

## Reusable Prompt

```
I want to set up the brand and online presence for my small business. Ask me one short
question at a time, only about what I have not already told you, and never invent
anything about my business. Then recommend the two or three modules that matter first, in
the order they depend on each other, and wait for me to pick before you build anything.
When I pick a module, output only the artifacts I asked for.
```

The shared contract and three reference files are external prerequisites, not installed by this router. Resolve sibling modules relative to the actual catalog skills root and report missing ones; do not silently install or claim a handoff ran. Some resource fields/counts may change independently; inspect the selected module rather than treating this table as a schema. If the user already requested a specific artifact, proceed through the appropriate module within that scope instead of requiring a second choice. Directory placement, profile completeness and tokens do not guarantee search rank or WCAG conformance; verify full flows and current platform eligibility before publishing.
