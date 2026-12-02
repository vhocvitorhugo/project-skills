# Conteúdo modularizado

| 7 | Organizer | `text` | `VARCHAR(255)` | `string` | Text | `Karan Malhotra` |
| 8 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 9 | Audience | `text` | `VARCHAR(255)` | `string` | Text | `All employees` |
| 10 | Budget | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `250000.00` |
| 11 | Actual Cost | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `98000.00` |
| 12 | Currency | `text` | `VARCHAR(255)` | `string` | Text | `INR` |
| 13 | RSVP Count | `number` | `NUMERIC` | `number` | Number | `38` |
| 14 | Attended Count | `number` | `NUMERIC` | `number` | Number | `38` |
| 15 | Attendance % | `number` | `NUMERIC` | `number` | Number | `96` |
| 16 | Feedback Score | `number` | `NUMERIC` | `number` | Number | `4` |
| 17 | Linked Calendar Entry | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `CAL-2026-W03` |
| 18 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Held` |
| 19 | Notes | `long_text` | `TEXT` | `string` | Text | `February session moved to a larger room; feedback asked for shorter sessions.` |
| 20 | Event ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

## Select Options

**Event Type**

```
Team Meeting | Training | Workshop | Social | Offsite | Review
```
**Status**

```
Planned | Confirmed | Held | Postponed | Cancelled
```

## Relations

Link fields: `Linked Calendar Entry`

## Examples

**Prompt**

```
We run about eight events a year and plan them in chat.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many events?
> **A:** Eight a year.
>
> **Q:** Sign-ups needed?
> **A:** Yes, for most.
>
> **Q:** Budget tracked?
> **A:** Not properly.

**Recommended next step** - offered, not built:

> One record per event with an owner, a date and a sign-up count, and a budget line only for events that have one.
>
> Workflow: Event listed → Sign-ups → Budget → Run → Feedback captured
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
- Does not book venues, send invitations or process payments.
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

- [Catalog](https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md) - find the relevant module, then read its skill.
- @people-directory - the employee master record most modules link to.
- @notification-reminder-hub - turns due dates in this module into reminders.

## Reusable Prompt

```
I want to set up town halls, trainings, outings and celebrations with budget and attendance for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

