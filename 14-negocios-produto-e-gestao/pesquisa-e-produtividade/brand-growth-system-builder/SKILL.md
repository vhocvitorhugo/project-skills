---
name: brand-growth-system-builder
description: 'Route requests across 13 brand and growth modules. Use when an SME needs help choosing branding, website, local SEO, content, or cloud-planning workflows.'
category: business
risk: safe
source: self
source_type: self
date_added: "2026-09-27"
author: WHOISABHISHEKADHIKARI
tags: [sme, brand, design-system, logo, print, website, gbp, local-seo, backlinks, citations, email, deck, social-media, code-of-conduct, observability, cloud, wcag, seo]
source_repo: WHOISABHISHEKADHIKARI/sme-ops-system-builder
portable: true
tools:
- claude-code
- cursor
- gemini-cli
- codex-cli
- antigravity
---
## Portabilidade

Esta skill é **agnóstica de IDE**: funciona em qualquer agente que carregue `SKILL.md` (Claude Code, Cursor, Codex, Gemini CLI, Antigravity, etc.). Substitua placeholders como `<agent-skills-dir>`, `<agent-project-dir>` e `<context-agent>` pelos caminhos do **seu** workspace.


## Supporting material availability

This catalog copy contains the inline guidance below, but does not include the following supporting paths. They are external prerequisites, not bundled files:

- `../../references/free-design-resource-map.md`
- `../../references/print-brand-kit-specs.md`
- `../../references/backlink-directory-master-list.md`

Obtain the required material from the [declared upstream source](https://github.com/WHOISABHISHEKADHIKARI/sme-ops-system-builder), or from a user-provided installation of that source. Resolve each path relative to that installation, inspect its contents, and verify any applicable license and execution prerequisites. Do not run a command or claim a referenced procedure was followed until its required file exists. Do not fabricate the missing scripts or treat an unrelated file with the same name as equivalent. Independent steps fully documented here can proceed within the user’s authorized scope; report any dependent step as unavailable.


# Brand & Growth System Builder

Router for 13 brand and growth modules: the design theme, the logo and image library, the
print brand kit, the business website, the Google Business Profile, the backlink and
citation directories, the email templates, the presentation deck, the social channels, the
professional code of conduct, the observability and cloud plan, and the free design
resource map.

The 13 modules are published flat, as siblings at `skills/<slug>/`. This pack is a router
and a catalog and holds no modules of its own; it only places a request on the dependency
order and names the module to load.

It works out what the business actually needs, then hands off to the one module skill that
matches. It never builds anything itself.

## Overview

A small business does not need 13 brand systems. It needs the two or three that make
someone pick it: a theme it can build against, a profile Google can rank, and one asset
set it does not re-make every month. This skill identifies the intent, asks only what is
still missing one question at a time, stops as soon as the answers stop changing the
route, then recommends two or three modules and waits for the user to pick.

Each module skill then runs the same contract: context first, a recommendation, and
artifacts only on request. This skill never emits a schema, a CSV, a token file or a
Notion template.

## When to Use This Skill

- "Set up our branding and website"
- "I need a Google Business Profile that ranks"
- "Where do I list my business for backlinks?"
- "Design a logo, letterhead and visiting card"
- "Set up our Facebook, LinkedIn and TikTok"
- "I need a code of conduct and email templates"
- "Plan our cloud spend and monitoring"

Do not use it when the user has already named one specific asset and just wants it - go
straight to that module skill when available.

## How It Works

Follow the shared execution contract. The module-specific rules below define only domain fields, decisions, calculations, and safety constraints.

### Step 1 - Identify intent

Read the request and pick the intent before asking anything.

- "set up" / "build" / "create" -> artifacts wanted; go to Step 2.
- "review" / "is this right" / "audit" -> a check, not a build; answer from what they share.
- "how do I ..." -> advice question; answer directly, offer the build only if it helps.
- "fix" -> something already exists and is wrong; capture the current state, then Step 2.

### Step 2 - Ask only what is missing

One question per message. Skip anything already answered in any earlier message. The five
groups below are the only intake; take only the ones that change the answer.

- **Business** - What does the business do, in one line? / Who is the customer? / Physical
  address customers can visit, or service-area only? / City, country.
- **Brand** - Name as it must appear everywhere, spelling included? / One primary colour
  already decided? / Any logo, colours or documents in use today?
- **Digital** - Is there a website today, on which platform? / Who writes the copy? / Any
  social accounts already open?
- **Reach** - How many people, and how many locations or staff? / One office or several?
  / B2B, retail, service or mixed?
- **Outcome** - What has to exist in 30 days? / Who signs off on brand decisions?

Never invent a business fact. Names, addresses, phone numbers, colours, domains and
follower counts that the user has not supplied are `Unknown` and stay that way.

### Step 3 - Hold the internal context

```yaml
module: brand-growth-system-builder
intent: null            # set up | fix | review | report | import
scale: null             # Starter | Growth | Scale, only if it changes the answer
areas:
  "Business": null
  "Brand": null
  "Digital": null
  "Reach": null
  "Outcome": null
requested_outputs: []
confirmed_facts: []
open_questions: []
```

### Step 4 - Recommend two or three modules

Pick the smallest set that gets to a live profile and a usable asset set. Rank them by
what unblocks the rest. Then stop and wait for the user to choose. Examples of the shape
of a route:

- Nothing exists: `design-theme-guide` -> `gbp-local-seo-intent` -> `business-website-setup`
- Profile live, no assets: `logo-image-design` -> `brand-kit-print-collateral` -> `linktree-link-hub`
- Website live, not ranking: `gbp-local-seo-intent` -> `seo-directory-backlinks` -> `presentation-deck`
- Team growing: `code-of-conduct` -> `business-email-template` -> `observability-cloud-planning`

### Step 5 - Never build here

This router produces no files. When the user picks a module, read its sibling SKILL.md and continue the requested work. Each module
skill owns its own artifacts and its own field list.

For Notion, read the selected module and then the Notion helper. Manual artifacts need
no connection; live workspace changes follow the shared execution contract.

## Examples

**Prompt**

```
We are launching a local service business. We need a consistent identity, a website,
and a Google Business Profile, but nothing exists yet.
```

**Route**

```
design-theme-guide -> logo-image-design -> gbp-local-seo-intent
```

## The Dependency Order

Brand decisions travel one way. Treat this as a suggested dependency order for visual assets, not a prerequisite for independent governance, research or profile accuracy work.

```
free-design-resources          (read-only research, safe to start at any time)
        |
design-theme-guide             (tokens: colour, type, space, contrast)
        |
logo-image-design              (mark, lockups, image library)
        |
brand-kit-print-collateral     (letterhead, visiting card, employee card, signature)
business-email-template        (templates + SPF/DKIM/DMARC)
linktree-link-hub              (single destination for every bio link)
        |
business-website-setup         (site structure, schema, NAP on every page)
gbp-local-seo-intent           (profile, categories, services, posts, reviews)
seo-directory-backlinks        (citations, directories, link profile)
social-media-setup            (Facebook, LinkedIn, TikTok, Facebook Page)
presentation-deck              (the 10-slide story built from all of the above)
        |
code-of-conduct                (independent, but needs the real role names)
observability-cloud-planning   (independent, needs real cost ceilings)
```

**Category map** - the modules are published flat, as siblings at
`skills/<slug>/`, not under this pack. Their categories describe the workflow
stage rather than adding a directory level. Counts are the 13 modules this
router hands off to.

## Module Catalog

### Layer 1: Foundation

The licensed inputs everything else is built from. Consult before an asset is made.

| Module | Code | Fits | Fields | Skill |
|---|---|---:|---:|---|
| Free Design Resources | - | Starter | 18 | `skills/free-design-resources/SKILL.md` |

### Layer 2: Brand Design

Tokens, then the mark, then what gets printed. This layer is upstream of all the others.

| Module | Code | Fits | Fields | Skill |
|---|---|---:|---:|---|
| Design Theme Guide | - | Starter | 24 | `skills/design-theme-guide/SKILL.md` |
| Logo & Image Design | - | Starter | 20 | `skills/logo-image-design/SKILL.md` |
| Brand Kit & Print Collateral | - | Starter | 23 | `skills/brand-kit-print-collateral/SKILL.md` |

### Layer 3: Acquire

Being found. The profile, the pages and the citations have to agree with each other.

| Module | Code | Fits | Fields | Skill |
|---|---|---:|---:|---|
| Business Website Setup | - | Growth | 24 | `skills/business-website-setup/SKILL.md` |
| GBP & Local SEO Intent | - | Starter | 26 | `skills/gbp-local-seo-intent/SKILL.md` |
| SEO Directories & Backlinks | - | Growth | 22 | `skills/seo-directory-backlinks/SKILL.md` |
| Link-in-Bio Hub | - | Starter | 16 | `skills/linktree-link-hub/SKILL.md` |

### Layer 5: Fulfil

The website module supplies the page register; there is no separate fourteenth page-register module in this router.

### Layer 6: Engage

The channels that carry the identity outward.

| Module | Code | Fits | Fields | Skill |
|---|---|---:|---:|---|
| Business Email Templates | - | Starter | 22 | `skills/business-email-template/SKILL.md` |
| Presentation Deck | - | Growth | 18 | `skills/presentation-deck/SKILL.md` |
| Social Media Setup | - | Starter | 22 | `skills/social-media-setup/SKILL.md` |

### Layer 7: Protect

The rule, and the evidence that it was read and followed up.

| Module | Code | Fits | Fields | Skill |
|---|---|---:|---:|---|
| Professional Code of Conduct | - | Starter | 17 | `skills/code-of-conduct/SKILL.md` |

### Layer 8: Operate

What is critical, what is measured, and what wakes a human.

## Referências complementares

Material extenso em `references/extended.md` (carregar `[Sob demanda]`).
