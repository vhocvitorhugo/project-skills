# Conteúdo modularizado

| 4 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 5 | Development Plan | `text` | `VARCHAR(255)` | `string` | Text | `Lead one workstream` |
| 6 | Due Date | `date` | `DATE` | `string, format: date` | Date | `2026-04-15` |
| 7 | Employee Name | `text` | `VARCHAR(255)` | `string` | Text | `Example Employee` |
| 8 | Increment Recommended | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 9 | KPI Score | `number` | `NUMERIC` | `number` | Number | `82` |
| 10 | Notes | `long_text` | `TEXT` | `string` | Text | `Synthetic quarterly review; manager draft awaiting calibration.` |
| 11 | OKR Score | `number` | `NUMERIC` | `number` | Number | `0.7` |
| 12 | Overall Rating | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `4 - Exceeds Expectations` |
| 13 | PIP Required | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 14 | Promotion Eligible | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 15 | Rating Label | `text` | `VARCHAR(255)` | `string` | Text | `Strong` |
| 16 | Review Date | `date` | `DATE` | `string, format: date` | Date | `2026-04-15` |
| 17 | Review ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |
| 18 | Review Period | `text` | `VARCHAR(255)` | `string` | Text | `Q1 2026` |
| 19 | Review Type | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Quarterly` |
| 20 | Reviewer | `text` | `VARCHAR(255)` | `string` | Text | `Example Reviewer` |
| 21 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Manager Review` |
| 22 | Strengths | `text` | `VARCHAR(255)` | `string` | Text | `Reliable under pressure` |

Draft reviews may omit scores, overall rating, event date and recommendation flags; blank is unknown, not zero or false. Finalisation requires named human review, evidence linked to the agreed goals, the employee’s response and an appeal/correction route. Define each score scale separately: the synthetic row uses behaviour 1–5, KPI 0–100 and OKR 0–1. Never average them without an agreed normalization and weighting rule. PIP, promotion and pay recommendations require human assessment and approval; do not derive them automatically from ratings or protected personal characteristics. Limit access and retention to the review’s stated purpose.

## Select Options

**Overall Rating**

```
1 - Needs Improvement | 2 - Developing | 3 - Meets Expectations | 4 - Exceeds Expectations | 5 - Outstanding
```
**Review Type**

```
Probation | Quarterly | Half Yearly | Annual | Mid Term
```
**Status**

```
Not Started | Self Review | Manager Review | Calibration | Finalised
```

## Relations

Link fields: none

## Examples

**Prompt**

```
Reviews are done on forms nobody can find a year later.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How often?
> **A:** Half yearly.
>
> **Q:** Ratings or scores?
> **A:** Both, 1 to 5.
>
> **Q:** Where stored?
> **A:** Email.

**Recommended next step** - offered, not built:

> Build the review form around goals and behaviours already tracked elsewhere, and store the record per cycle.
>
> Workflow: Review cycle → Self input → Manager review → Discussion → Record and actions
>
> Want the CSV, SQL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Keep display names identical across CSV and JSON; document normalized SQL identifiers.
- Use `relation` for anything that points at another table, `text` only for free text.
- Money fields are `currency`, never `text`. Dates are `date`, never free text.
- If the user requests an example row, keep it obviously fake so nobody imports it as real data.

## Limitations

- Empty template only. It does not compute payroll, tax, leave balances or KPIs.
- Notion relations need both databases imported before the link column resolves.
- Select options are a starting set. Rename them to match how the business talks.
- No automation, reminders or sync. Those need the integration layer.
- Does not make promotion or pay decisions, and carries no legal standing on its own.
- Legal, tax and HR review is still required before this drives real decisions.

## Security & Safety Notes

- Never fill in real names, salaries, medical or banking data. Placeholders only.
- Label example rows as synthetic, and keep bank details masked.
- Local reads, generation commands, and validation are part of a requested artifact build.
  External writes, messages, provisioning, and publication require authorization for that
  action and target; existing explicit authorization does not need to be repeated.
- If sensitive data is supplied, avoid repeating unnecessary identifiers. Use only what
  the requested review needs; keep generated templates empty. Do not claim deletion
  from the conversation or service storage.
- Privacy, legal and disciplinary cases need a qualified human reviewer before anything
  is acted on.

## Common Pitfalls

- **Problem:** a static mapping is described as a completed workspace build.
  **Solution:** deliver manual mappings without a connection; claim a live change only
  after the authorized tool operation succeeds.
- **Problem:** asked all six questions in one message.
  **Solution:** ask one, wait, and drop any the first answer already covered.
- **Problem:** built a full system when one table was asked for.
  **Solution:** build what was requested; mention the parent skill separately.
- **Problem:** all four artifacts drift apart.
  **Solution:** derive all four from the field list in this file, never by hand.
- **Problem:** Notion import shows every column as Text.
  **Solution:** that is expected. Apply the property mapping table once, after import.

## Related Skills

- [Module Catalog](https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md) - find the relevant module, then read its skill.
- [People Directory](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/people-directory/SKILL.md) - the employee master record most modules link to.
- @notification-reminder-hub - turns due dates in this module into reminders.

## Reusable Prompt

```
I want to set up structured reviews for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

