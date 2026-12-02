# Conteúdo modularizado

| 6 | KR3 Progress % | `number` | `NUMERIC` | `number` | Number | `40` |
| 7 | Key Result 1 | `text` | `VARCHAR(255)` | `string` | Text | `Reduce churn to 4%` |
| 8 | Key Result 2 | `text` | `VARCHAR(255)` | `string` | Text | `Ship 20 client sites` |
| 9 | Key Result 3 | `text` | `VARCHAR(255)` | `string` | Text | `NPS above 50` |
| 10 | Last Updated | `date` | `DATE` | `string, format: date` | Date | `2026-08-15` |
| 11 | Level | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `L1` |
| 12 | Notes | `long_text` | `TEXT` | `string` | Text | `Synthetic Q3 check-in; equal-weight progress is 58.33 percent.` |
| 13 | OKR ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |
| 14 | Owner | `text` | `VARCHAR(255)` | `string` | Text | `Sneha Iyer` |
| 15 | Parent OKR | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `OKR-2026-COMPANY` |
| 16 | Progress % | `number` | `NUMERIC` | `number` | Number | `58.33` |
| 17 | Quarter | `text` | `VARCHAR(255)` | `string` | Text | `Q3` |
| 18 | Start Date | `date` | `DATE` | `string, format: date` | Date | `2026-07-01` |
| 19 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Active` |
| 20 | Year | `text` | `VARCHAR(255)` | `string` | Text | `2026` |

## Select Options

**Level**

```
L1 | L2 | L3 | L4 | L5 | M1 | M2
```
**Status**

```
Draft | Active | At Risk | Closed
```

## Relations

Link fields: `Parent OKR`

## Examples

**Prompt**

```
We set goals in January and never looked at them again.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many objectives?
> **A:** Three for the company.
>
> **Q:** Who owns them?
> **A:** Department heads.
>
> **Q:** How often reviewed?
> **A:** Not at all currently.

**Recommended next step** - offered, not built:

> Cascade company to team to person, and review progress on a fixed cadence. Three key results per objective is the practical limit.
>
> Workflow: Objective → Key results → Owner → Progress update → Review → Close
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
- Does not assess individual performance or connect to compensation. Three key results is this template’s capacity, not a universal OKR limit. Leave unused/unknown KR progress absent, not zero. Define baselines, targets, direction, evidence and weights; only average comparable progress values with an agreed missing-value rule. The example uses (75+60+40)/3 = 58.33%. Parent OKR text does not enforce a valid acyclic hierarchy; formulas, check-in dates and authorization need implementation.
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
I want to set up goal alignment for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

