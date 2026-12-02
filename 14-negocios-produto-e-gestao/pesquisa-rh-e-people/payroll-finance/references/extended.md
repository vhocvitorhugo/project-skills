# Conteúdo modularizado

| 7 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 8 | Employee Name | `text` | `VARCHAR(255)` | `string` | Text | `Aarav Sharma` |
| 9 | HRA | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `260000.00` |
| 10 | Month | `text` | `VARCHAR(255)` | `string` | Text | `2026-03` |
| 11 | Net Pay | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `958700.00` |
| 12 | Notes | `long_text` | `TEXT` | `string` | Text | `Synthetic March register; displayed components reconcile to net pay.` |
| 13 | Pay Period | `text` | `VARCHAR(255)` | `string` | Text | `2026-03` |
| 14 | Payment Date | `date` | `DATE` | `string, format: date` | Date | `2026-04-07` |
| 15 | Payment Method | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Bank Transfer` |
| 16 | Payroll ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |
| 17 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Paid` |
| 18 | TA (Travel Allowance) | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `19200.00` |
| 19 | Year | `text` | `VARCHAR(255)` | `string` | Text | `2026` |

## Select Options

**Payment Method**

```
Bank Transfer | UPI | Card | Cash | Cheque | NEFT/RTGS
```
**Status**

```
Draft | Submitted | Approved | Paid | Reconciled
```

## Relations

Link fields: none

## Examples

**Prompt**

```
Payroll runs in a spreadsheet and finance re-keys everything.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Who runs it?
> **A:** Our accountant.
>
> **Q:** Variable pay?
> **A:** Yes, bonuses.
>
> **Q:** How many people?
> **A:** Twelve.

**Recommended next step** - offered, not built:

> Treat payroll as an input record for finance, not a calculator. If you need calculation, use payroll software and record the result.
>
> Workflow: Payroll input → Validation → Payroll run → Register update → Finance and tax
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
- Does not calculate pay, deduct tax or transfer money. DA is a currency amount across every format. Payment Date remains absent until confirmed paid; never invent it for Draft/Submitted records. The synthetic arithmetic is 650000+97500+14500+260000+19200−82500=958700 INR, not a tax/legal payroll rule. Confirm components, period, currency and authoritative payroll output; restrict salary access and exports, and retain approval/reconciliation evidence separately.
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
- [people-directory](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/people-directory/SKILL.md) - the employee master record most modules link to.
- @notification-reminder-hub - turns due dates in this module into reminders.

## Reusable Prompt

```
I want to set up compensation for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

