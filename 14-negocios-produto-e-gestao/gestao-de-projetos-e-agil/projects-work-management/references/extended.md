# Conteúdo modularizado

| 3 | Budget | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `250000.00` |
| 4 | Currency | `text` | `VARCHAR(255)` | `string` | Text | `INR` |
| 5 | Invoices | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `INV-1041, INV-1042` |
| 6 | Client / Stakeholder | `text` | `VARCHAR(255)` | `string` | Text | `Northwind Traders` |
| 7 | Client Account | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `Northwind Traders` |
| 8 | Client Satisfaction Score | `number` | `NUMERIC` | `number` | Number | `4` |
| 9 | Deliverables | `text` | `VARCHAR(255)` | `string` | Text | `Wireframes, Build, Launch` |
| 10 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 11 | End Date | `date` | `DATE` | `string, format: date` | Date | `2026-04-30` |
| 12 | Milestones | `text` | `VARCHAR(255)` | `string` | Text | `Wireframes, Build, Launch` |
| 13 | Notes | `long_text` | `TEXT` | `string` | Text | `Client check-in on 12 Feb; scope revisit agreed for March.` |
| 14 | Priority | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Low` |
| 15 | Progress % | `number` | `NUMERIC` | `number` | Number | `60` |
| 16 | Project ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |
| 17 | Project Manager | `text` | `VARCHAR(255)` | `string` | Text | `Example Manager` |
| 18 | Project Type | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Fixed Price` |
| 19 | Sprint | `text` | `VARCHAR(255)` | `string` | Text | `Sprint 3` |
| 20 | Start Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-05` |
| 21 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Active` |
| 22 | Team Members | `text` | `VARCHAR(255)` | `string` | Text | `Example Member A, Example Member B` |

Draft projects may have unknown cost, budget, dates, satisfaction and progress; leave those blank rather than inventing zero or a rating. The synthetic satisfaction score uses a 1–5 scale, while progress is 0–100 stored as a plain number (60, not 0.60); document the actual scale and progress basis used. End Date means planned finish here; record actual completion separately when needed and require end ≥ start when both are known. Invoices and Client Account contain source identifiers for manual relation resolution, not enforced SQL foreign keys; use normalized link tables if multiple IDs must be queryable. Actual cost, invoiced revenue and paid cash are different measures and must not be summed interchangeably.

## Select Options

**Priority**

```
Low | Medium | High | Urgent
```
**Project Type**

```
Fixed Price | Time and Material | Retainer | Internal
```
**Status**

```
Planning | Active | On Hold | Completed | Cancelled
```

## Relations

Link fields: `Invoices`, `Client Account`

## Examples

**Prompt**

```
Project status is asked for in chat every week.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many active?
> **A:** Six.
>
> **Q:** Tool today?
> **A:** A task board, used inconsistently.
>
> **Q:** Estimates?
> **A:** Rarely.

**Recommended next step** - offered, not built:

> Use the project tool people already update for tasks, and keep this as the register of projects, owners, dates and health.
>
> Workflow: Project created → Owner and dates → Tasks tracked → Status review → Closed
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
- Does not schedule people, replace a project tool or manage dependencies automatically.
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
- @people-directory - the employee master record most modules link to.
- @notification-reminder-hub - turns due dates in this module into reminders.

## Reusable Prompt

```
I want to set up work delivery for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

