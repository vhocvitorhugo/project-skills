# Conteúdo modularizado

| 11 | Expense ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |
| 12 | Notes | `long_text` | `TEXT` | `string` | Text | `Synthetic approved claim awaiting reimbursement.` |
| 13 | Project/Cost Centre | `text` | `VARCHAR(255)` | `string` | Text | `CC-200 Website Redesign` |
| 14 | Budget Line | `text` | `VARCHAR(255)` | `string` | Text | `BL-114 Travel` |
| 15 | Receipt Attached | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `TRUE` |
| 16 | Reimbursement Date | `date` | `DATE` | `string, format: date` | Date | `(blank until paid)` |
| 17 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Approved` |
| 18 | Submission Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |

## Select Options

**Approval Level**

```
Manager | Finance | Owner | Auto Approved
```
**Category**

```
General | Operations | Finance | People | Compliance
```
**Status**

```
Draft | Submitted | Approved | Reimbursed | Rejected
```

## Relations

Link fields: none

## Examples

**Prompt**

```
Claims come on paper and nobody knows what was reimbursed.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Approval limit?
> **A:** 5,000 per claim.
>
> **Q:** Receipt required?
> **A:** Always.
>
> **Q:** How do you track it?
> **A:** A paper register.

**Recommended next step** - offered, not built:

> Build a claim form that forces receipt and amount, then route by limit. Keep the finance reconciliation as a separate monthly step.
>
> Workflow: Claim submitted → Manager approval → Finance check → Reimbursement → Monthly reconciliation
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
- Does not pay anything or connect to a bank or accounting system. Reimbursement Date stays absent until payment is confirmed. Define whether Amount includes Tax Amount, the currency, receipt exceptions and approval limits before calculating totals; this schema does not enforce routing, tax recoverability or prevent duplicate claims. A receipt checkbox is not a retained receipt or an approval audit trail.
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
I want to set up claims for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

