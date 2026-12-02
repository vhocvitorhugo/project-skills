# Conteúdo modularizado

| 8 | Confirmation Letter Issued | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 9 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 10 | Employee Name | `text` | `VARCHAR(255)` | `string` | Text | `Aarav Sharma` |
| 11 | End Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-31` |
| 12 | Manager | `text` | `VARCHAR(255)` | `string` | Text | `Sneha Iyer` |
| 13 | Mentor / Buddy | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `Priya Nair + Rohit Verma` |
| 14 | Milestones Met | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 15 | Notes | `long_text` | `TEXT` | `string` | Text | `Synthetic completed reviews; equal-weight mean is 4.33 out of 5.` |
| 16 | Overall Score | `number` | `NUMERIC` | `number` | Number | `4.33` |
| 17 | Probation ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |
| 18 | Start Date | `date` | `DATE` | `string, format: date` | Date | `2026-06-01` |
| 19 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `In Progress` |

## Select Options

**Status**

```
Not Started | In Progress | Passed | Failed | Extended
```

## Relations

Link fields: `Mentor / Buddy`

## Examples

**Prompt**

```
We have 6 people on probation and one review was missed entirely.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Probation length?
> **A:** 90 days.
>
> **Q:** Review points?
> **A:** At 30, 60 and 90 days.
>
> **Q:** Who confirms?
> **A:** The department head.

**Recommended next step** - offered, not built:

> One record per person with the start date, review dates and the confirmation decision. Keep the criteria attached to the record.
>
> Workflow: Enrolment → First review → Mid review → Final review → Confirmed or extended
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
- Does not decide employment outcomes or provide legal guidance. Future review scores and Overall Score remain absent until assessed; never insert zero for unknown. Agree the rubric, score bounds, weights, review evidence and authorized decision owner before calculation. The synthetic three-score equal-weight mean is (4+4+5)/3 ≈ 4.33, not an automatic confirmation decision; current status may await the decision/letter. Relation text is not an enforced foreign key.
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
I want to set up new hire evaluation for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

