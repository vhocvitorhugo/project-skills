---
name: advanced-analytics-dashboard
description: 'Dashboard metric register: metric, source module, formula, period, value, target, trend, owner and last-updated, as CSV, SQL, JSON Schema or Notion on request. Use for KPI dashboards.'
category: business
risk: safe
source: self
source_type: self
date_added: '2026-09-26'
author: WHOISABHISHEKADHIKARI
tags:
- sme
- business
- operations
- database
- csv
- notion
- sql
- analyze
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



# Advanced Analytics Dashboard

**What it is:** A register for analytics metrics and their sources; it does not train or run predictive models.

## Overview

Works out the smallest useful **Advanced Analytics Dashboard** setup for the business in front of it, then
builds it only when asked. The default output is a short recommendation, not a
spreadsheet. Artifacts - CSV, SQL DDL, JSON Schema, Notion mapping - are produced on
request, from one field list so they cannot drift apart.

Layer: Layer 9: Analyze. Fits: Scale stage. Table code: n/a.

## When to Use This Skill

- analytics dashboard
- predictive metrics
- kpi dashboard template
- business metrics dashboard

Also use it when the user says "predictive insights", or describes the same process happening in a
spreadsheet, a document or someone inboxes.

Do not use it for: payroll calculation, tax filing, or legal advice. This skill produces
empty templates by default. A requested review may transiently use supplied data; minimize it rather than claiming the host never processes it.

## How It Works

Follow the shared execution contract. The module-specific rules below define only domain fields, decisions, calculations, and safety constraints.

The upstream shared contract is not bundled; use this file directly. Confirm metric units, aggregation grain, period, timezone and source freshness. Missing values are not zero; show targets only when supplied.

### Step 1 - Identify intent

Read the request and pick the intent before asking anything.

- "set up" or "build" or "create" -> the user wants artifacts; go to Step 2.
- "our process is ..." or "it is in a sheet" -> the user wants to move an existing process; capture it, then Step 2.
- "is this right" or "review" or "audit" -> the user wants a check, not a build; answer from what they share.
- "how do I ..." -> advice question; answer directly and offer the build only if it helps.

Ask only if this is the highest-value missing fact; otherwise proceed without an opener:

> **Q:** Which decision is the dashboard meant to support?

### Step 2 - Ask only what is missing

Skip anything the user already answered, in any earlier message. Ask the rest one at a
time, and stop as soon as the remaining answers would not change the output.

- **Decision** - Which decision? / Who makes it? / How often?
- **Data** - Which sources? / How many rows? / How fresh does it need to be?
- **Measures** - Which metrics? / How many? / Compared against what?
- **Current process** - Do you have a dashboard? / Manual or tool-based? / Is it trusted?
- **Outcome** - What do you need? / A metric set, a layout or both?

Never invent an answer. If the user does not know, record it as unknown and carry on.

### Step 3 - Hold the internal context

Hold the answers in this shape. It stays internal - it is not shown to the user unless
they ask, and it never carries a value the user did not give.

```yaml
module: advanced-analytics-dashboard
intent: null            # setup | advice | review | fix | build | convert | export
scale: null             # Starter | Growth | Scale, only if the answer changes it
areas:
  "Decision": null
  "Data": null
  "Measures": null
  "Current process": null
  "Outcome": null
requested_outputs: []   # csv | sql | json | notion | xlsx - requested formats only
confirmed_facts: []     # only what the user actually said
open_questions: []      # the unanswered ones, in the order worth asking
```

### Step 4 - Recommend the smallest workflow

If an artifact was requested, build it after resolving essential missing facts. Otherwise give a short recommendation and offer the relevant artifact.

**Recommended approach:** Start with the decision, then add one metric per part of it. Layout is a late decision and rarely the problem.

**Why this one:** Dashboards fail from metric sprawl, not from design. Fix the decision and the metric count first, and the layout follows.

**Workflow:** Metric defined → Source data → Calculation → Refresh → Decision review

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

For an Excel-compatible CSV, use UTF-8 with a byte order mark so Excel opens the
text correctly. A CSV is not an `.xlsx` workbook; create `.xlsx` only when the user
requests a workbook.
A CSV carries no types, so after it, name the columns
that need a number, date or currency format applied.

```csv
Metric,Category,Source Module,Formula or Method,Period,Value,Target,Trend,Owner,Last Updated,Metric ID
Net revenue,General,Invoices & Billing,"Revenue invoiced minus credits in the stated period.",Example Period,1000,1100,Example trend (not calculated),Example Owner,2026-01-15,
```

```sql
CREATE TABLE advanced_analytics_dashboard (
  metric VARCHAR(255),
  category VARCHAR(100),
  source_module VARCHAR(255),
  formula_or_method VARCHAR(255),
  period VARCHAR(255),
  value NUMERIC,
  target NUMERIC,
  trend VARCHAR(255),
  owner VARCHAR(255),
  last_updated DATE,
  metric_id SERIAL PRIMARY KEY,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Advanced Analytics Dashboard",
  "type": "object",
  "additionalProperties": false,
  "properties": {
      "Metric": { "type": "string" },
      "Category": { "type": "string" },
      "Source Module": { "type": "string" },
      "Formula or Method": { "type": "string" },
      "Period": { "type": "string" },
      "Value": { "type": "number" },
      "Target": { "type": "number" },
      "Trend": { "type": "string" },
      "Owner": { "type": "string" },
      "Last Updated": { "type": "string", "format": "date" },
      "Metric ID": { "type": "integer" }
  },
  "required": []
}
```

```markdown
| CSV column | Notion property | Set after import |
|---|---|---|
| Metric | Title | Use as the database title |
| Category | Select (add options after import) | Convert to Select, add options: "General", "Operations", "Finance", "People", "Compliance" |
| Source Module | Text | Leave as Text |
| Formula or Method | Text | Leave as Text |
| Period | Text | Leave as Text |
| Value | Number | Convert to Number |
| Target | Number | Convert to Number |
| Trend | Text | Leave as Text |
| Owner | Text | Leave as Text |
| Last Updated | Date | Convert to Date |
| Metric ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`,
and anything pointing at another table stays `relation`.

Illustrative SQL uses PostgreSQL identity/timestamp syntax. Derive optional/required fields from confirmed business needs; an unknown target is not a reason to fabricate a value. A nonzero denominator is required for per-client metrics, which are distinct from total net revenue.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Metric | `text` | `VARCHAR(255)` | `string` | Text | `Net revenue` |
| 2 | Category | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `General` |
| 3 | Source Module | `text` | `VARCHAR(255)` | `string` | Text | `Invoices & Billing` |
| 4 | Formula or Method | `text` | `VARCHAR(255)` | `string` | Text | `Revenue invoiced minus credits in the stated period.` |
| 5 | Period | `text` | `VARCHAR(255)` | `string` | Text | `2026-03` |
| 6 | Value | `number` | `NUMERIC` | `number` | Number | `1000` |
| 7 | Target | `number` | `NUMERIC` | `number` | Number | `100` |
| 8 | Trend | `text` | `VARCHAR(255)` | `string` | Text | `Up 3 months running` |
| 9 | Owner | `text` | `VARCHAR(255)` | `string` | Text | `Example Owner` |
| 10 | Last Updated | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 11 | Metric ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

## Select Options

**Category**

```
General | Operations | Finance | People | Compliance
```

## Relations

Link fields: none

## Examples

**Prompt**

```
We have a dashboard with 30 tiles that nobody uses.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Which decision?
> **A:** Which projects need attention.
>
> **Q:** Data sources?
## Referências complementares

Material extenso em `references/extended.md` (carregar `[Sob demanda]`).
