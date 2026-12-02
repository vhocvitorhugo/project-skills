# Conteúdo modularizado

| 7 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 8 | Duration (Hours) | `number` | `NUMERIC` | `number` | Number | `2.5` |
| 9 | Employee Name | `text` | `VARCHAR(255)` | `string` | Text | `Aarav Sharma` |
| 10 | Course Request | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `CRS-2026-018` |
| 11 | LMS ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |
| 12 | Mandatory | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 13 | Notes | `long_text` | `TEXT` | `string` | Text | `Course completion tracked to the February cohort; one learner has not started.` |
| 14 | Progress % | `number` | `NUMERIC` | `number` | Number | `60` |
| 15 | Provider | `text` | `VARCHAR(255)` | `string` | Text | ` Udemy` |
| 16 | Score | `number` | `NUMERIC` | `number` | Number | `4` |
| 17 | Skills Gained | `text` | `VARCHAR(255)` | `string` | Text | `Advanced SQL, stakeholder mapping, contract review.` |
| 18 | Start Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-03` |
| 19 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `In Progress` |

## Select Options

**Course Category**

```
General | Operations | Finance | People | Compliance
```
**Status**

```
Not Started | Enrolled | In Progress | Completed | Failed | Expired
```

## Relations

Link fields: `Course Request`

## Examples

**Prompt**

```
We send people to courses and lose the certificates.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many people?
> **A:** About 20.
>
> **Q:** Certificates?
> **A:** Yes, worth keeping.
>
> **Q:** Mandatory training?
> **A:** Two courses a year.

**Recommended next step** - offered, not built:

> Track enrolment, completion and certificate per person, and only add mandatory flags if something is actually enforced.
>
> Workflow: Enrolment → Progress → Completion → Certificate → Record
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
- Does not host courses or send learners anywhere.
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
I want to set up learning management for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

