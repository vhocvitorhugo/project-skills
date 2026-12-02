# Conteúdo modularizado

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Tax Record | `text` | `VARCHAR(255)` | `string` | Text | `TAX-2026-03` |
| 2 | Tax Type | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `GST` |
| 3 | Tax Period | `text` | `VARCHAR(255)` | `string` | Text | `2026-03` |
| 4 | Period Start | `date` | `DATE` | `string, format: date` | Date | `2026-03-01` |
| 5 | Period End | `date` | `DATE` | `string, format: date` | Date | `2026-03-31` |
| 6 | Tax Collected on Sales | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `354000.00` |
| 7 | Tax Paid on Purchases | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `82000.00` |
| 8 | Withholding Tax Deducted | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `2700.00` |
| 9 | Withholding Tax Paid to Us | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `2700.00` |
| 10 | Net Tax Payable | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `272000.00` |
| 11 | Currency | `text` | `VARCHAR(255)` | `string` | Text | `INR` |
| 12 | Filing Due Date | `date` | `DATE` | `string, format: date` | Date | `2026-04-15` |
| 13 | Filed Date | `date` | `DATE` | `string, format: date` | Date | `2026-04-15` |
| 14 | Payment Date | `date` | `DATE` | `string, format: date` | Date | `2026-04-15` |
| 15 | Filing Reference | `text` | `VARCHAR(255)` | `string` | Text | `TAX-2026-03-Q1` |
| 16 | Prepared By | `text` | `VARCHAR(255)` | `string` | Text | `Example Preparer` |
| 17 | Reviewed By | `text` | `VARCHAR(255)` | `string` | Text | `Example Reviewer` |
| 18 | Days to Due | `integer` | `INTEGER` | `integer` | Number | `0` |
| 19 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Filed` |
| 20 | Notes | `long_text` | `TEXT` | `string` | Text | `Filed with the accountant; working papers saved.` |
| 21 | Tax ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

The example dates and amounts are synthetic, not a statutory GST deadline or validated tax calculation. Its as-of date is 2026-04-15, so days to due is 0. Derive days to due as filing due date minus an explicitly recorded as-of date; do not store a permanently fixed countdown. Filed and payment dates remain blank until those events occur. Record the entity, jurisdiction, tax scheme, currency and official deadline source before using the register. Keep withholding deducted from suppliers separate from withholding credited to the business; net payable must come from reconciled accountant-approved working papers, not a universal subtraction of these columns.

## Select Options

**Tax Type**

```
GST | VAT | TDS | TCS | Service Tax | Income Tax | Withholding
```
**Status**

```
Draft | Filed | Paid | Overdue | Amended
```

## Relations

Link fields: none

## Examples

**Prompt**

```
Our accountant asks for figures every quarter and we assemble them manually.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Which taxes?
> **A:** VAT and corporation tax.
>
> **Q:** Who files?
> **A:** Our accountant.
>
> **Q:** Source data?
> **A:** Invoices, but not consistently.

**Recommended next step** - offered, not built:

> Keep the tax register as a record of periods, amounts and filing status, and let the accountant or filing tool do the calculation.
>
> Workflow: Period opened → Source data recorded → Amount entered → Filed → Reconciled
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
- Does not calculate tax, file returns or give tax advice.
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
I want to set up tax collected, tax paid, withholding and filing deadlines per period for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

