---
name: gbp-local-seo-intent
description: 'Google Business Profile register: element, primary and supporting keywords, search intent, landing page, post dates, review rating and reply status, visibility and status. Use for local SEO.'
category: business
risk: safe
source: self
source_type: self
date_added: "2026-09-27"
author: WHOISABHISHEKADHIKARI
tags: [sme, gbp, google-business-profile, local-seo, local-pack, map-pack, intent, categories, services, reviews, posts, photos, attributes, csv, sql, notion]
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



# GBP & Local SEO Intent

**What it is:** the Google Business Profile taken from claimed to complete, with the search-intent map behind it - which query means what, which one the profile should answer, and what proves the answer is right.

## Overview

Works out the smallest useful profile for the business in front of it, then builds it only
when asked. The default output is a short recommendation, not a profile. The GBP register -
CSV, SQL DDL, JSON Schema, Notion mapping - is produced on request, from one field list so
the four cannot drift apart.

Layer: Layer 3: Acquire. Fits: Starter stage. Table code: n/a.

**The rule this table exists to enforce:** five different things are recorded in one place
and must not be confused - the profile itself, the services, the posts, the reviews, and
the questions. A `Row Type` discriminator keeps them apart, because a profile update and a
review reply are different actions with different owners, and merging them turns the
register into a log nothing can be filtered out of.

**The second rule:** local rank is relevance, distance and prominence. A profile controls
relevance directly and prominence partly. Nobody can buy a better local rank, and this skill
never suggests otherwise.

## When to Use This Skill

- Google Business Profile, Google My Business, GMB, GBP
- map pack, local pack, local SEO, "near me" searches
- "we do not appear on Google Maps"
- categories, services, products, attributes, business description
- GBP posts, updates, offers, events
- reviews, review replies, review strategy
- Bing Places, Apple Business Connect, and the other map surfaces
- local keyword and intent research

Do not use it for: the website's own page structure (`business-website-setup`), off-site
directory citations (`seo-directory-backlinks`), or paid advertising - which buys clicks,
not rank.

## How It Works

Follow the shared execution contract. The module-specific rules below define only domain fields, decisions, calculations, and safety constraints.

### Step 1 - Identify intent

Read the request and pick the intent before asking anything.

- "set up" / "claim" / "we do not have one" -> artifacts wanted; go to Step 2.
- "we have one, it is not showing" -> something exists; capture the current state, then
  Step 2.
- "review" / "audit" / "what is wrong with it" -> a check, not a build.
- "which keywords" / "why do we not rank" -> an intent question, not a build.

Ask only if this is the highest-value missing fact; otherwise proceed without an opener:

> **Q:** What is the business called, and what does one line of it actually do?

### Step 2 - Ask only what is missing

Treat ambiguous replies as unanswered and ask which explicit option the user means. Record unknown values as `Unknown`; `Unknown` is not zero. A record must not be `Done` when a required check fails.

Skip anything already answered. Ask the rest one at a time, and stop as soon as the
remaining answers would not change the profile spec.

- **Location** - Can customers visit a physical address, or is it a service-area business?
  / One location or several? / City, country, and the exact address as it should print?
- **What it does** - The full service list, in the words customers would use? / What does
  a new customer ask for first? / Is there a second, different kind of work?
- **Current state** - Is a profile already claimed and verified? / Who owns the login, and
  is it a personal account or a shared one? / What is the review count and average now?
- **Proof** - Can the premises be photographed, inside and out? / Is there a team, a
  process, stock or equipment worth showing? / Any seasonal or by-appointment behaviour?
- **Engagement** - Who reviews replies, and how fast? / Is anyone being asked for a
  review, and by what method? / Is there time to post weekly?

Never invent an answer. Address, phone, categories, services, review counts, ratings,
keywords, opening hours and metrics the user has not supplied are `Unknown`. A review count
is a measurement, never an estimate.

### Step 3 - Hold the internal context

```yaml
module: gbp-local-seo-intent
intent: null            # set up | fix | review | report | import
scale: null             # Starter | Growth | Scale, only if the answer changes it
areas:
  "Location": null
  "What It Does": null
  "Current State": null
  "Proof": null
  "Engagement": null
requested_outputs: []
confirmed_facts: []
open_questions: []
```

### Step 4 - Recommend the smallest workflow

Build an already requested artifact without asking again. For advice-only requests, give a short recommendation and offer the relevant artifact.

**Recommended approach:** One verified profile with the most specific accurate primary
category, up to secondary categories that are genuinely true, a service list in the words
customers use, the business description written plainly with the service area named, and
opening hours including special hours. Choose a sustainable posting cadence and a neutral process for asking genuine customers for honest reviews, with useful replies; no weekly quota guarantees ranking. Photographs of the real premises, added
monthly. Every field mirrored onto Bing Places and Apple Business Connect, and the intent
map written down so the same terms are used on the website.

**Why this one:** The profile is the strongest asset a local business owns, and completeness
beats cleverness. Complete accurate information and authentic reviews can help visibility; weekly posts do not guarantee outperforming competitors. And the intent map is what stops the
website, the profile and the directories using three different words for the same service.

**Workflow:** Address type confirmed → Primary category chosen as the most specific true
one → Secondary categories added → Services listed in customer words → Description written
and services named → Photos added of the real premises → Bing and Apple mirrored → Weekly
post scheduled → Review request process running → Replies written within the week →
Intent map shared with the website and the directories

### Step 5 - Build only on request

Once the user asks for it, derive the fields from the confirmed context and emit the
requested artifacts. For machine-readable text, keep prose outside the data; for files,
provide a usable link. Report material validation failures or limitations separately.

**A selected Notion output is rendered by `notion-manual-import`, so route the
Notion step there.** When the user selects Notion, hand that step to
@notion-manual-import: it holds the CSV, the property
mapping, the import steps and the verification checklist, and it renders the Field
Reference below instead of defining a table of its own. Do not restate the mapping
here and do not improvise the import steps. Manual CSV and mapping outputs need no
connection. For requested workspace changes, follow the shared contract: verify actual
tool access and the target before writing. A user saying "connected" is not tool evidence.
Never ask for a Notion password or token.

```csv
Row ID,Row Type,GBP Element,Value,Primary Keyword,Supporting Keywords,Search Intent,Landing Page URL,Media Attached,Post Type,Call To Action,Publish Date,Expiry Date,Review Rating,Review Date,Review Reply Status,Reviewer Response,Category Role,Visibility,Action Type,Data Quality Status,Verified,Owner,Review Date Check,Status,Notes
,Profile,Business description,"Example Retail is a home and kitchen goods shop in Example City selling cookware, storage and small appliances, with same-day local delivery across Example City and the surrounding area. Walk in for advice, order online, or call the shop.",example retail example city,"home and kitchen goods shop; small appliance shop",Local intent,https://example.com/,None,None,None,,, , ,Not applicable,Not applicable,Not applicable,Public,Set up,Incomplete,false,Unknown,2026-10-27,Planned,"Example row - replace every value before use."
```

```sql
-- Engine assumption: PostgreSQL. For another engine use the engine's auto-increment
-- equivalent and keep the rest portable.
CREATE TABLE gbp_record (
  row_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  row_type VARCHAR(100) NOT NULL,
  gbp_element VARCHAR(255) NOT NULL,
  value TEXT,
  primary_keyword VARCHAR(255),
  supporting_keywords TEXT,
  search_intent VARCHAR(100) NOT NULL,
  landing_page_url TEXT,
  media_attached VARCHAR(100) NOT NULL,
  post_type VARCHAR(100) NOT NULL,
  call_to_action VARCHAR(100),
  publish_date DATE,
  expiry_date DATE,
  review_rating NUMERIC(2,1),
  review_date DATE,
  review_reply_status VARCHAR(100) NOT NULL,
  reviewer_response TEXT,
  category_role VARCHAR(50) NOT NULL,
  visibility VARCHAR(50) NOT NULL,
  action_type VARCHAR(100) NOT NULL,
  data_quality_status VARCHAR(100) NOT NULL,
  verified BOOLEAN,
  owner VARCHAR(255),
  review_date_check DATE,
  status VARCHAR(50) NOT NULL,
  notes TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  CONSTRAINT gbp_row_type CHECK (row_type IN ('Profile','Service','Category','Attribute','Post','Review','Question','Photo','Product')),
  CONSTRAINT gbp_rating_range CHECK (review_rating IS NULL OR (review_rating >= 1 AND review_rating <= 5)),
  CONSTRAINT gbp_data_quality CHECK (data_quality_status IN ('Complete','Incomplete','Needs Review','Blocked')),
  CONSTRAINT gbp_category_role CHECK (category_role IN ('Primary','Secondary','Not applicable')),
  CONSTRAINT gbp_expiry_after_publish CHECK (expiry_date IS NULL OR publish_date IS NULL OR expiry_date >= publish_date)
);

CREATE INDEX idx_gbp_record_row_type ON gbp_record (row_type);
CREATE INDEX idx_gbp_record_status ON gbp_record (status);
CREATE INDEX idx_gbp_record_reply ON gbp_record (review_reply_status);
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "GBP & Local SEO Intent",
  "type": "object",
  "additionalProperties": false,
  "properties": {
      "Row ID": { "type": "integer" },
      "Row Type": { "type": "string" },
      "GBP Element": { "type": "string" },
      "Value": { "type": "string" },
      "Primary Keyword": { "type": "string" },
      "Supporting Keywords": { "type": "string" },
      "Search Intent": { "type": "string" },
      "Landing Page URL": { "type": "string", "format": "uri" },
      "Media Attached": { "type": "string" },
      "Post Type": { "type": "string" },
      "Call To Action": { "type": "string" },
      "Publish Date": { "type": "string", "format": "date" },
      "Expiry Date": { "type": "string", "format": "date" },
      "Review Rating": { "type": "number" },
      "Review Date": { "type": "string", "format": "date" },
      "Review Reply Status": { "type": "string" },
      "Reviewer Response": { "type": "string" },
      "Category Role": { "type": "string" },
      "Visibility": { "type": "string" },
      "Action Type": { "type": "string" },
      "Data Quality Status": { "type": "string" },
      "Verified": { "type": "boolean" },
      "Owner": { "type": "string" },
      "Review Date Check": { "type": "string", "format": "date" },
      "Status": { "type": "string" },
      "Notes": { "type": "string" }
  },
  "required": [
      "Row Type",
      "GBP Element",
      "Search Intent",
## Referências complementares

Material extenso em `references/extended.md` (carregar `[Sob demanda]`).
