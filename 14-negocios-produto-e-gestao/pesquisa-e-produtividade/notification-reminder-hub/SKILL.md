---
name: notification-reminder-hub
description: 'Notification register: title, type, priority, recipient and department, message, linked record, trigger module, scheduled and sent dates and status. Use for reminder tracking.'
category: business
risk: safe
source: self
source_type: self
date_added: "2026-09-26"
author: WHOISABHISHEKADHIKARI
tags: [sme, business, operations, database, csv, notion, sql, analyze]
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



# Notification & Reminder Hub

**What it is:** Automated alerts.

## Overview

Works out the smallest useful **Notification & Reminder Hub** setup for the business in front of it, then
builds it only when asked. The default output is a short recommendation, not a
spreadsheet. Artifacts - CSV, SQL DDL, JSON Schema, Notion mapping - are produced on
request, from one field list so they cannot drift apart.

Layer: Layer 9: Analyze. Fits: Growth stage. Table code: n/a.

## When to Use This Skill

- reminder hub
- notification tracker
- automated alerts log
- task reminder system

Also use it when the user says "automated alerts", or describes the same process happening in a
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

> **Q:** Which reminders are people missing?

### Step 2 - Ask only what is missing

Skip anything the user already answered, in any earlier message. Ask the rest one at a
time, and stop as soon as the remaining answers would not change the output.

- **Reminders** - Which ones? / How many? / How often each?
- **Delivery** - Which channel? / How often can you message people? / Any quiet hours?
- **Ownership** - Who owns each reminder? / What data triggers it? / Opt-outs?
- **Current process** - Anything automated? / Calendar or manual? / What gets missed?
- **Outcome** - What do you need? / A reminder list, a rule set or both?

Never invent an answer. If the user does not know, record it as unknown and carry on.

### Step 3 - Hold the internal context

Hold the answers in this shape. It stays internal - it is not shown to the user unless
they ask, and it never carries a value the user did not give.

```yaml
module: notification-reminder-hub
intent: null            # setup | advice | review | fix | build | convert | export
scale: null             # Starter | Growth | Scale, only if the answer changes it
areas:
  "Reminders": null
  "Delivery": null
  "Ownership": null
  "Current process": null
  "Outcome": null
requested_outputs: []   # csv | sql | json | notion | xlsx - requested formats only
confirmed_facts: []     # only what the user actually said
open_questions: []      # the unanswered ones, in the order worth asking
```

### Step 4 - Recommend the smallest workflow

If an artifact was requested, build it after resolving essential missing facts. Otherwise give a short recommendation and offer the relevant artifact.

**Recommended approach:** Map each reminder to a trigger, an owner and a channel, and drop any reminder nobody acts on. Reminder volume decays fast.

**Why this one:** Reminder systems fail from volume and repetition. Start with the few that change behaviour, and make each one owned.

**Workflow:** Trigger → Rule checked → Message sent → Acknowledged → Escalated if ignored

### Step 5 - Build only on request

Once the user asks for it, derive the fields from the confirmed context and emit the
requested artifacts. For machine-readable text, keep prose outside the data; for files,
provide a usable link. Report material validation failures or limitations separately.

**A selected Notion output is rendered by `notion-manual-import`, so route the
Notion step there.** When the user selects Notion, hand that step to
[notion-manual-import](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/notion-manual-import/SKILL.md): it holds the CSV, the property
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
Notification Title,Department,Message,Notification ID,Priority,Recipient,Related Record,Scheduled Date,Sent Date,Status,Trigger Module,Type
Probation review due,Delivery,Probation review due on 28 Sep. Book a slot with your manager.,,Low,Rohit Verma,REC-2026-042,2026-09-24,2026-09-24,Delivered,Contract & Document Renewal,Email
```

```sql
CREATE TABLE notification_reminder_hub (
  notification_title VARCHAR(255),
  department VARCHAR(255),
  message TEXT,
  notification_id SERIAL PRIMARY KEY,
  priority VARCHAR(100) NOT NULL,
  recipient VARCHAR(255),
  related_record VARCHAR(255),  -- relation -> target record
  scheduled_date DATE NOT NULL,
  sent_date DATE,
  status VARCHAR(100) NOT NULL,
  trigger_module VARCHAR(255),
  type VARCHAR(100) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_notification_reminder_hub_status ON notification_reminder_hub (status);
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Notification & Reminder Hub",
  "type": "object",
  "additionalProperties": false,
  "properties": {
      "Notification Title": { "type": "string" },
      "Department": { "type": "string" },
      "Message": { "type": "string" },
      "Notification ID": { "type": "integer" },
      "Priority": { "type": "string" },
      "Recipient": { "type": "string" },
      "Related Record": { "type": "string" },
      "Scheduled Date": { "type": "string", "format": "date" },
      "Sent Date": { "type": ["string", "null"], "format": "date" },
      "Status": { "type": "string" },
      "Trigger Module": { "type": "string" },
      "Type": { "type": "string" }
  },
  "required": [
      "Priority",
      "Scheduled Date",
      "Status",
      "Type"
  ]
}
```

```markdown
| CSV column | Notion property | Set after import |
|---|---|---|
| Notification Title | Title | Use as the database title |
| Department | Text | Leave as Text |
| Message | Text | Leave as Text |
| Notification ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
| Priority | Select (add options after import) | Convert to Select, add options: "Low", "Medium", "High", "Urgent" |
| Recipient | Text | Leave as Text |
| Related Record | Relation (link to the target database) | Convert to Relation, link to the target database |
| Scheduled Date | Date | Convert to Date |
| Sent Date | Date | Convert to Date |
| Status | Select (add options after import) | Convert to Select, add options: "Scheduled", "Sent", "Delivered", "Failed", "Cancelled" |
| Trigger Module | Text | Leave as Text |
| Type | Select (add options after import) | Convert to Select, add options: "Email", "WhatsApp", "Slack", "Calendar", "Task" |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`,
and anything pointing at another table stays `relation`.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Notification Title | `text` | `VARCHAR(255)` | `string` | Text | `Probation review due` |
| 2 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 3 | Message | `long_text` | `TEXT` | `string` | Text | `Probation review due on 28 Sep. Book a slot with your manager.` |
| 4 | Notification ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |
| 5 | Priority | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Low` |
| 6 | Recipient | `text` | `VARCHAR(255)` | `string` | Text | `Rohit Verma` |
| 7 | Related Record | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `REC-2026-042` |
| 8 | Scheduled Date | `date` | `DATE` | `string, format: date` | Date | `2026-09-24` |
| 9 | Sent Date | `date` | `DATE` | `string, format: date` | Date | `2026-09-24` |
| 10 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Delivered` |
| 11 | Trigger Module | `text` | `VARCHAR(255)` | `string` | Text | `Contract & Document Renewal` |
| 12 | Type | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Email` |

## Select Options

**Priority**

```
Low | Medium | High | Urgent
```
**Status**

```
Scheduled | Sent | Delivered | Failed | Cancelled
```
**Type**

```
Email | WhatsApp | Slack | Calendar | Task
```

## Relations
## Referências complementares

Material extenso em `references/extended.md` (carregar `[Sob demanda]`).
