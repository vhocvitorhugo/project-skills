---
name: budget-cash-flow
description: 'Budget against actual by department, category and period, with budget and actual amounts, variance, percentage used and linked expenses. Use for budget tracking or cash-flow reviews.'
category: business
risk: safe
source: self
source_type: self
date_added: "2026-09-26"
author: WHOISABHISHEKADHIKARI
tags: [sme, business, operations, database, csv, notion, sql, operate]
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



# Budget & Cash Flow

**What it is:** Budget against actual by department and month, plus cash in and out.

## Overview

Works out the smallest useful **Budget & Cash Flow** setup for the business in front of it, then
builds it only when asked. The default output is a short recommendation, not a
spreadsheet. Artifacts - CSV, SQL DDL, JSON Schema, Notion mapping - are produced on
request, from one field list so they cannot drift apart.

Layer: Layer 8: Operate. Fits: Growth stage. Table code: n/a.

## When to Use This Skill

- budget tracker
- cash flow forecast
- budget vs actual
- department budget sheet

Also use it when the user says "budget against actual by department and month, plus cash in and out", or describes the same process happening in a
spreadsheet, a document or someone inboxes.

Do not use it for: payroll calculation, tax filing, or legal advice. This skill produces
empty templates only - it never holds or processes real employee or customer data.

## How It Works

Follow the shared execution contract. The module-specific rules below define only domain fields, decisions, calculations, and safety constraints.

### Step 1 - Identify intent

Read the request and pick the intent before asking anything.

- "set up" or "build" or "create" -> the user wants artifacts; go to Step 2.
- "our process is ..." or "it is in a sheet" -> the user wants to move an existing process; capture it, then Step 2.
- "is this right" or "review" or "audit" -> the user wants a check, not a build; answer from what they share.
- "how do I ..." -> advice question; answer directly and offer the build only if it helps.

Ask only if this is the highest-value missing fact; otherwise proceed without an opener:

> **Q:** How far ahead do you budget?

### Step 2 - Ask only what is missing

Skip anything the user already answered, in any earlier message. Ask the rest one at a
time, and stop as soon as the remaining answers would not change the output.

- **Horizon** - How many months or years? / Monthly or annual? / By department or whole?
- **Inputs** - Actual numbers available? / Payroll and rent known? / Forecast confidence?
- **Ownership** - Who owns the budget? / Who updates it? / How often revised?
- **Current process** - Is it a spreadsheet? / How often updated? / Is it current?
- **Outcome** - What do you need? / A budget template, a cash view or both?

Never invent an answer. If the user does not know, record it as unknown and carry on.

### Step 3 - Hold the internal context

Hold the answers in this shape. It stays internal - it is not shown to the user unless
they ask, and it never carries a value the user did not give.

```yaml
module: budget-cash-flow
intent: null            # setup | advice | review | fix | build | convert | export
scale: null             # Starter | Growth | Scale, only if the answer changes it
areas:
  "Horizon": null
  "Inputs": null
  "Ownership": null
  "Current process": null
  "Outcome": null
requested_outputs: []   # csv | sql | json | notion | xlsx - requested formats only
confirmed_facts: []     # only what the user actually said
open_questions: []      # the unanswered ones, in the order worth asking
```

### Step 4 - Recommend the smallest workflow

If an artifact was requested, build it after resolving essential missing facts. Otherwise give a short recommendation and offer the relevant artifact.

**Recommended approach:** Build the budget once per year and the cash view monthly, and record the variance rather than rewriting the whole forecast.

**Why this one:** Cash flow fails from stale forecasts, not from a missing template. A monthly refresh of a small model beats a detailed annual plan nobody updates.

**Workflow:** Budget set → Monthly actuals entered → Variance calculated → Cash position → Forecast revised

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
Budget Line,Line Type,Department,Category,Period,Fiscal Year,Budget Amount,Actual Amount,Variance,Used %,Linked Expenses,Owner,Status,Notes,Budget ID,Currency
BL-2026-001,Income,Delivery,General,2026-03,FY2026,600.00,400.00,-200.00,67,EXP-EXAMPLE-001,Example Owner,Active,Forecast refreshed after the February numbers; the delivery line is still optimistic.,,USD
```

```sql
CREATE TABLE budget_cash_flow (
  budget_line VARCHAR(255) NOT NULL,
  line_type VARCHAR(100) NOT NULL,
  department VARCHAR(255),
  category VARCHAR(100) NOT NULL,
  period VARCHAR(255),
  fiscal_year VARCHAR(255),
  currency CHAR(3) NOT NULL,
  budget_amount NUMERIC(14,2) NOT NULL,
  actual_amount NUMERIC(14,2) NOT NULL,
  variance NUMERIC(14,2),
  used_pct NUMERIC,
  linked_expenses VARCHAR(255),  -- relation -> target record
  owner VARCHAR(255),
  status VARCHAR(100) NOT NULL,
  notes TEXT,
  budget_id SERIAL PRIMARY KEY,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_budget_cash_flow_status ON budget_cash_flow (status);
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Budget & Cash Flow",
  "type": "object",
  "additionalProperties": false,
  "properties": {
      "Budget Line": { "type": "string" },
      "Line Type": { "type": "string" },
      "Department": { "type": "string" },
      "Category": { "type": "string" },
      "Period": { "type": "string" },
      "Fiscal Year": { "type": "string" },
      "Currency": { "type": "string", "pattern": "^[A-Z]{3}$" },
      "Budget Amount": { "type": "number" },
      "Actual Amount": { "type": "number" },
      "Variance": { "type": "number" },
      "Used %": { "type": "number" },
      "Linked Expenses": { "type": "string" },
      "Owner": { "type": "string" },
      "Status": { "type": "string" },
      "Notes": { "type": "string" },
      "Budget ID": { "type": "integer" }
  },
  "required": [
      "Budget Line",
      "Line Type",
      "Currency",
      "Category",
      "Budget Amount",
      "Actual Amount",
      "Status"
  ]
}
```

```markdown
| CSV column | Notion property | Set after import |
|---|---|---|
| Budget Line | Title | Use as the database title |
| Line Type | Select (add options after import) | Convert to Select, add options: "Income", "Expense", "Cash In", "Cash Out" |
| Department | Text | Leave as Text |
| Category | Select (add options after import) | Convert to Select, add options: "General", "Operations", "Finance", "People", "Compliance" |
| Period | Text | Leave as Text |
| Fiscal Year | Text | Leave as Text |
| Currency | Text | Use the agreed three-letter currency code |
| Budget Amount | Number (format: currency) | Convert to Number, set format to Currency |
| Actual Amount | Number (format: currency) | Convert to Number, set format to Currency |
| Variance | Number (format: currency) | Convert to Number, set format to Currency |
| Used % | Number | Convert to Number |
| Linked Expenses | Relation (link to the target database) | Convert to Relation, link to the target database |
| Owner | Text | Leave as Text |
| Status | Select (add options after import) | Convert to Select, add options: "Draft", "Approved", "Active", "Revised", "Closed" |
| Notes | Text | Leave as Text |
| Budget ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`,
and anything pointing at another table stays `relation`.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Budget Line | `text` | `VARCHAR(255)` | `string` | Title | `BL-2026-001` |
| 2 | Line Type | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Income` |
| 3 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 4 | Category | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `General` |
| 5 | Period | `text` | `VARCHAR(255)` | `string` | Text | `2026-03` |
| 6 | Fiscal Year | `text` | `VARCHAR(255)` | `string` | Text | `FY2026` |
| 7 | Budget Amount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `600.00` |
| 8 | Actual Amount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `400.00` |
| 9 | Variance | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `-200.00` |
| 10 | Used % | `number` | `NUMERIC` | `number` | Number | `67` |
| 11 | Linked Expenses | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `EXP-EXAMPLE-001` |
| 12 | Owner | `text` | `VARCHAR(255)` | `string` | Text | `Example Owner` |
| 13 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Active` |
| 14 | Notes | `long_text` | `TEXT` | `string` | Text | `Forecast refreshed after the February numbers; the delivery line is still optimistic.` |
| 15 | Budget ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

| 16 | Currency | `text` | `CHAR(3)` | `string` | Text | `USD` |
## Referências complementares

Material extenso em `references/extended.md` (carregar `[Sob demanda]`).
