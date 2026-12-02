# Conteúdo modularizado

| 10 | Offer Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 11 | Offer Expiry | `date` | `DATE` | `string, format: date` | Date | `2026-02-01` |
| 12 | Joining Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 13 | Probation Period (Days) | `number` | `NUMERIC` | `number` | Number | `90` |
| 14 | Approver | `text` | `VARCHAR(255)` | `string` | Text | `Sneha Iyer` |
| 15 | Signed Via | `text` | `VARCHAR(255)` | `string` | Text | `DocuSign` |
| 16 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Offered` |
| 17 | Notes | `long_text` | `TEXT` | `string` | Text | `Offer sent and awaiting acceptance; proposed start date remains unconfirmed.` |
| 18 | Offer ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

## Select Options

**Grade Level**

```
L1 | L2 | L3 | L4 | L5 | M1 | M2
```
**Employment Type**

```
Full Time | Part Time | Contract | Intern | Consultant
```
**Status**

```
Draft | Offered | Negotiation | Accepted | Declined | Withdrawn | Joined
```

## Relations

Link fields: `Recruitment Record`

## Examples

**Prompt**

```
We make offers over email and then re-type everything into payroll.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Probation length?
> **A:** 6 months.
>
> **Q:** Who approves?
> **A:** The owner.
>
> **Q:** How many offers?
> **A:** Two or three a month.

**Recommended next step** - offered, not built:

> Store the offer as a record with version, approver and expiry. The template is secondary; the record is what you lose today.
>
> Workflow: Draft record created → Offer approved → Offer sent → Candidate decision recorded → Onboarding started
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
- Does not generate contracts or send legally binding documents.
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
- [notification-reminder-hub](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/notification-reminder-hub/SKILL.md) - turns due dates in this module into reminders.

## Reusable Prompt

```
I want to set up formal hiring record for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

