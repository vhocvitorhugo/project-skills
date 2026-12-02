# Conteúdo modularizado

| 17 | Case ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

## Select Options

**Case Type**

```
Misconduct | Performance | Attendance | Policy Breach | Grievance
```
**Confidential**

```
Restricted | Highly Restricted
```
**Status**

```
Opened | Investigation | Hearings | Decision | Appeals | Closed
```

## Relations

Link fields: `Linked Performance Review`, `Linked Issue`

## Examples

**Prompt**

```
We need to run a performance improvement plan and keep it clean.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Formal or informal?
> **A:** Formal PIP.
>
> **Q:** How long?
> **A:** 90 days.
>
> **Q:** Who owns it?
> **A:** HR with the manager.

**Recommended next step** - offered, not built:

> Run this as a documented case with a start, review dates and an outcome, whatever stage the process is at.
>
> Workflow: Case opened → Goals and review date → Review → Outcome → Closure and appeal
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
- Does not give legal advice. Employment law varies and needs a qualified reviewer. End Date is optional while open; label a planned end date separately from actual closure. Confidentiality labels do not enforce permissions: restrict case access, attachments, export and retention to authorized roles, with an audit trail. Never default disciplinary records to public. Do not infer misconduct from a missed target or let scores automatically decide sanctions; preserve response and appeal evidence.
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
I want to set up performance issues for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

