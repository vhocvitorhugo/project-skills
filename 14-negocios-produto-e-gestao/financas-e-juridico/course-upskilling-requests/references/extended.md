# Conteúdo modularizado

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Request Title | `text` | `VARCHAR(255)` | `string` | Text | `Promotion to L3` |
| 2 | Employee Name | `text` | `VARCHAR(255)` | `string` | Text | `Aarav Sharma` |
| 3 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 4 | Course Name | `text` | `VARCHAR(255)` | `string` | Text | `Advanced SQL` |
| 5 | Provider | `text` | `VARCHAR(255)` | `string` | Text | ` Udemy` |
| 6 | Course Link | `url` | `TEXT` | `string, format: uri` | URL | `https://example.com/courses/safety` |
| 7 | Linked Skill Gap | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `GAP-2026-003` |
| 8 | Reason | `text` | `VARCHAR(255)` | `string` | Text | `Skill gap identified in the quarterly review` |
| 9 | Cost | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `98000.00` |
| 10 | Currency | `text` | `VARCHAR(255)` | `string` | Text | `INR` |
| 11 | Duration (Hours) | `number` | `NUMERIC` | `number` | Number | `2.5` |
| 12 | Start Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 13 | Manager Approval | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 14 | HR Approval | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 15 | Finance Approval | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 16 | Budget Line | `text` | `VARCHAR(255)` | `string` | Text | `BL-114 Travel` |
| 17 | Service Bond (Months) | `number` | `NUMERIC` | `number` | Number | `12` |
| 18 | Enrolled in LMS | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 19 | Completion Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 20 | Certificate Received | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 21 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Approved` |
| 22 | Course Request ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

## Select Options

**Status**

```
Requested | Approved | Scheduled | In Progress | Completed | Rejected
```

## Relations

Link fields: `Linked Skill Gap`

## Examples

**Prompt**

```
Course requests come by email and get lost in the thread.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Budget per person?
> **A:** Around 2,000 a year.
>
> **Q:** Who approves?
> **A:** Manager and finance.
>
> **Q:** Tracked now?
> **A:** Only in email.

**Recommended next step** - offered, not built:

> Route by cost, and record the decision. Tracking completion only matters if completion affects something.
>
> Workflow: Request → Manager approval → Finance approval → Enrolment → Completion and certificate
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
- Does not deliver courses or manage an LMS.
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
I want to set up staff ask for a course, managers and finance approve, lms tracks it for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

