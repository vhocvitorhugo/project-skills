# Conteúdo modularizado

| Other Deductions | Number (format: currency) | Convert to Number, set format to Currency |
| Net Salary/Wages | Number (format: currency) | Convert to Number, set format to Currency |
| Payment Date | Date | Convert to Date |
| Payment Mode | Select (add options after import) | Convert to Select, add options: "Bank Transfer", "Cash", "Cheque", "Digital Payment" |
| Ledger Account | Text | Leave as Text |
| Approval Reference | Text | Leave as Text |
| Payroll Liability Balance | Number (format: currency) | Convert to Number, set format to Currency |
| Statutory Reconciliation Status | Select (add options after import) | Convert to Select, add options: "Reconciled", "Pending", "Variance" |
| Source Document | Relation (link to the target database) | Convert to Relation, link to the target database |
| Prepared By | Text | Leave as Text |
| Reviewed By | Text | Leave as Text |
| Status | Select (add options after import) | Convert to Select, add options: "Not started", "In progress", "Blocked", "Done", "Cancelled" |
| Notes | Text | Leave as Text |
| Salary Record ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`,
and anything pointing at another table stays `relation`.

## Arithmetic and record integrity

The synthetic example uses base gross 96,000 excluding allowances 8,400. Employee deductions are 1,600 + TDS 3,600 + employee PF 7,680 + other 500 = 13,380; net pay = 96,000 + 8,400 - 13,380 = 91,020. The general Deductions field means additional deductions only, not the total; rename it in all outputs if that meaning is unclear. The example assumes TDS and PF remain undeposited (liability 11,280) and other deductions settled. Employer contributions, accruals, partial payments and adjustments require separate fields/allocations; never infer statutory rates or deadlines from these figures.

Confirm jurisdiction, currency, pay-run/employee grain, period ordering and days. A run title repeats per employee; preserve a unique string Salary Record ID and enforce a run/employee key where appropriate. Use SQL NULL / JSON null / empty CSV cells for unknown numeric values, with a documented missing-data state; never zero or a literal Unknown in numeric cells. The Field Reference describes non-null values; schemas above define nullability. Require actual approvals, payment evidence and deposit allocation before Done/Reconciled; a status label alone is not evidence. updated_at requires application or trigger maintenance. Escape formula-leading spreadsheet text while preserving original identifiers separately.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Payroll Run | `text` | `VARCHAR(255)` | `string` | Title | `PAYRUN-2026-08` |
| 2 | Employee | `text` | `VARCHAR(255)` | `string` | Text | `Rohit Menon` |
| 3 | Employee ID | `text` | `VARCHAR(255)` | `string` | Text | `EMP-0114` |
| 4 | Department | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Operations` |
| 5 | Period Start | `date` | `DATE` | `string, format: date` | Date | `2026-08-01` |
| 6 | Period End | `date` | `DATE` | `string, format: date` | Date | `2026-08-31` |
| 7 | Attendance Days | `number` | `NUMERIC` | `number` | Number | `26` |
| 8 | Paid Days | `number` | `NUMERIC` | `number` | Number | `26` |
| 9 | Gross Salary/Wages | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `96000.00` |
| 10 | Allowances | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `8400.00` |
| 11 | Deductions | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `1600.00` |
| 12 | TDS | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `3600.00` |
| 13 | SSF/PF Contribution | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `7680.00` |
| 14 | Other Deductions | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `500.00` |
| 15 | Net Salary/Wages | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `91020.00` |
| 16 | Payment Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-28` |
| 17 | Payment Mode | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Bank Transfer` |
| 18 | Ledger Account | `text` | `VARCHAR(255)` | `string` | Text | `Salaries & Wages` |
| 19 | Approval Reference | `text` | `VARCHAR(255)` | `string` | Text | `APR-PR-2026-08` |
| 20 | Payroll Liability Balance | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `11280.00` |
| 21 | Statutory Reconciliation Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Pending` |
| 22 | Source Document | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `DOC-2026-0470` |
| 23 | Prepared By | `text` | `VARCHAR(255)` | `string` | Text | `Sneha Iyer` |
| 24 | Reviewed By | `text` | `VARCHAR(255)` | `string` | Text | `Ananya Rao` |
| 25 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `In progress` |
| 26 | Notes | `long_text` | `TEXT` | `string` | Text | `Synthetic: base gross excludes allowances; total employee deductions 13380.00. TDS 3600.00 plus employee PF 7680.00 remain undeposited; other deductions already settled.` |
| 27 | Salary Record ID | `id` | `VARCHAR(255) PRIMARY KEY` | `string` | Text (preserve source ID) | `SAL-ID-0114` |

## Select Options

**Department**

```
Sales | Purchase | Accounts | Payroll | Admin | Finance | Operations
```
**Payment Mode**

```
Bank Transfer | Cash | Cheque | Digital Payment
```
**Statutory Reconciliation Status**

```
Reconciled | Pending | Variance
```
**Status**

```
Not started | In progress | Blocked | Done | Cancelled
```

## Relations

Link fields: `Source Document`

## Examples

**Prompt**

```
Payroll runs on a sheet and at month end we cannot tell what is still owed as PF.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many people on the payroll?
> **A:** Nine, all salaried.
>
> **Q:** Who prepares the wage sheet?
> **A:** Our bookkeeper, from the attendance sheet.
>
> **Q:** Who deposits the PF and TDS?
> **A:** Our accountant, monthly.

**Recommended next step** - offered, not built:

> One record per employee per pay run holding the period, the days, the gross, the deductions and the net, and let the payroll package do the calculation.
>
> Workflow: Attendance recorded → Wage sheet prepared → Approved → Paid → Liability carried → Statutory reconciled
>
> Want the CSV, SQL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Keep display names identical across CSV and JSON; document normalized SQL identifiers.
- Use `relation` for anything that points at another table, `text` only for free text.
- Money fields are `currency`, never `text`. Dates are `date`, never free text.
- One record per employee per run. A run-level row hides the person who caused the variance.
- Carry the statutory contribution as a liability until the deposit is actually made.
- Have a named reviewer sign the run before payment is released.
- If the user requests an example row, keep it obviously fake so nobody imports it as real data.

## Limitations

- Empty template only. It does not calculate payroll, compute TDS or PF, or pay anyone.
- It does not file statutory returns or make deposits, and it gives no payroll or tax advice.
- Payroll calculation and statutory filing stay with a qualified person. This only holds the
  record of what they decided.
- It never holds real salary or employee data. Anyone who needs that uses the payroll system.
- Notion relations need both databases imported before the link column resolves.
- Select options are a starting set. Rename them to match how the business talks.
- No automation, reminders or sync. Those need the integration layer.
- Legal, tax and HR review is still required before this drives real decisions.

## Security & Safety Notes

- Never fill in real names, salaries, bank details, ID numbers or health information.
  Placeholders only.
- Payroll data is sensitive personal data. Keep it in the payroll system, not in a template.
- Label example rows as synthetic, and keep account numbers masked.
- Local reads, generation commands, and validation are part of a requested artifact build.
  External writes, messages, provisioning, and publication require authorization for that
  action and target; existing explicit authorization does not need to be repeated.
- If sensitive data is supplied, avoid repeating unnecessary identifiers. Use only what
  the requested review needs; keep generated templates empty. Do not claim deletion
  from the conversation or service storage.
- Pay, disciplinary and grievance decisions need a qualified human reviewer. Never let this
  output drive one on its own.

## Common Pitfalls

- **Problem:** a static mapping is described as a completed workspace build.
  **Solution:** deliver manual mappings without a connection; claim a live change only
  after the authorized tool operation succeeds.
- **Problem:** asked all six questions in one message.
  **Solution:** ask one, wait, and drop any the first answer already covered.
- **Problem:** one row for the whole month, not per employee.
  **Solution:** split it. A run-level total cannot be reconciled to a person's deduction.
- **Problem:** the PF contribution is expensed and forgotten.
  **Solution:** carry it in `Payroll Liability Balance` until the deposit is made, then
  reconcile it.
- **Problem:** `Statutory Reconciliation Status` is left on `Pending` for months.
  **Solution:** close it against the deposit challan, not against the payroll sheet.
- **Problem:** all four artifacts drift apart.
  **Solution:** derive all four from the field list in this file, never by hand.
- **Problem:** Notion import shows every column as Text.
  **Solution:** that is expected. Apply the property mapping table once, after import.

## Related Skills

- @accounting-audit-system-builder - routes to this skill and the other accounting modules.
- @expense-accounting - books the salary and wage lines into the expense register.
- @payment-accounting - records the bank or cash payment that settles the net figure.
- @tds-booking-payment - carries the salary TDS into the statutory register and return.
- @source-document-filing - stores the signed wage sheet and the deposit challan.

## Reusable Prompt

```
I want to set up payroll booked, paid and reconciled against attendance and statutory liabilities for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema and a Notion property mapping. Data only.
```
