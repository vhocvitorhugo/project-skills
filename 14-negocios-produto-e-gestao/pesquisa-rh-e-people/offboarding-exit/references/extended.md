# Conteúdo modularizado

| 9 | Handover Owner | `text` | `VARCHAR(255)` | `string` | Text | `Sneha Iyer` |
| 10 | Knowledge Transfer Done | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 11 | Assets Returned | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 12 | Access Removed | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 13 | Accounts to Close | `number` | `NUMERIC` | `number` | Number | `6` |
| 14 | Final Settlement Done | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 15 | Exit Interview Done | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 16 | Rehire Eligible | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `TRUE` |
| 17 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `In Progress` |
| 18 | Exit ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

## Select Options

**Exit Type**

```
Resignation | Termination | Retirement | End of Contract | Other
```
**Status**

```
Initiated | In Progress | Completed | Cancelled
```

## Relations

Link fields: none

## Examples

**Prompt**

```
Our last three exits were handled differently by three different people.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many people?
> **A:** Three this year.
>
> **Q:** Any checklist?
> **A:** Not a written one.
>
> **Q:** Who owns it?
> **A:** Whoever noticed first.

**Recommended next step** - offered, not built:

> Run a dated checklist from the agreed last day, and record the exit reason while the person can still be asked for feedback.
>
> Workflow: Exit agreed → Checklist started → Access and equipment closed → Final pay confirmed → Exit recorded and reviewed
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
- Does not revoke access itself, terminate employment or provide legal advice on the exit. Access Removed needs per-account evidence and an owner/date; a checkbox or account count alone does not prove revocation. Rehire eligibility may remain unknown until an authorized decision; do not infer it from departure type.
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
- [notification-reminder-hub](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/notification-reminder-hub/SKILL.md) - turns due dates in this module into reminders.

## Reusable Prompt

```
I want to set up structured departure for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

