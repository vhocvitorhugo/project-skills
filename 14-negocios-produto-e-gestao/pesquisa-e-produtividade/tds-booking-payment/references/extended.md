# Conteúdo modularizado

| Reviewed By | Text | Leave as Text |
| Status | Select (add options after import) | Convert to Select, add options: "Not started", "In progress", "Blocked", "Done", "Cancelled" |
| Notes | Text | Leave as Text |
| TDS ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`,
and anything pointing at another table stays `relation`.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | TDS Record Number | `text` | `VARCHAR(255)` | `string` | Title | `TDS-2026-0194` |
| 2 | Tax Period | `text` | `VARCHAR(255)` | `string` | Text | `2026-08` |
| 3 | Nature of Payment | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Professional Fees` |
| 4 | Payee Name | `text` | `VARCHAR(255)` | `string` | Text | `Pixelworks Studio` |
| 5 | Payee PAN | `text` | `VARCHAR(255)` | `string` | Text | `PAN-MASKED-EXAMPLE` |
| 6 | Transaction Reference | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `EXP-2026-0338` |
| 7 | Payment Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-18` |
| 8 | Gross Payment/Base | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `32500.00` |
| 9 | TDS Rate % | `number` | `NUMERIC` | `number` | Number | `10` |
| 10 | TDS Deducted | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `3250.00` |
| 11 | Deducted On | `date` | `DATE` | `string, format: date` | Date | `2026-08-18` |
| 12 | TDS Payable Ledger | `text` | `VARCHAR(255)` | `string` | Text | `TDS Payable - Professional Fees` |
| 13 | Deposit Date | `date` | `DATE` | `string, format: date` | Date | `2026-09-15` |
| 14 | Challan/Bank Reference | `text` | `VARCHAR(255)` | `string` | Text | `CHL-2026-0912` |
| 15 | Amount Deposited | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `2925.00` |
| 16 | Return Filed Date | `date` | `DATE` | `string, format: date` | Date | `2026-10-15` |
| 17 | Return Reference | `text` | `VARCHAR(255)` | `string` | Text | `TDS-Q2-2026-PF` |
| 18 | Ledger Reconciliation | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Variance` |
| 19 | Variance Amount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `325.00` |
| 20 | Reconciliation Frequency | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Monthly` |
| 21 | Prepared By | `text` | `VARCHAR(255)` | `string` | Text | `Sneha Iyer` |
| 22 | Reviewed By | `text` | `VARCHAR(255)` | `string` | Text | `Vikram Singh` |
| 23 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `In progress` |
| 24 | Notes | `long_text` | `TEXT` | `string` | Text | `Synthetic allocation: deducted 3250.00 minus deposited allocation 2925.00 leaves 325.00 pending; no legal timeliness or filing acceptance asserted.` |
| 25 | TDS ID | `id` | `VARCHAR(255) PRIMARY KEY` | `string` | Text (preserve source ID) | `TDS-001` |

## Select Options

**Nature of Payment**

```
Professional Fees | Contractor Payment | Rent | Salary | Commission | Interest | Contract Payment | Other
```
**Ledger Reconciliation**

```
Reconciled | Variance | Pending
```
**Reconciliation Frequency**

```
Monthly | Quarterly
```
**Status**

```
Not started | In progress | Blocked | Done | Cancelled
```

## Relations

Link fields: `Transaction Reference`

## Examples

**Prompt**

```
We deduct TDS on a few vendor payments and only find out at filing that the deposit is short.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Which payments are in scope?
> **A:** Professional fees and rent, mostly.
>
> **Q:** Where do the rates come from?
> **A:** Our accountant sends them each year.
>
> **Q:** Who files the return?
> **A:** The same accountant, quarterly.

**Recommended next step** - offered, not built:

> One record per deduction and payee, carrying the gross, the rate applied, the tax deducted, the deposit, the return and the reconciliation result for the period.
>
> Workflow: Transaction identified → Rate applied → TDS deducted → Ledger updated → Deposited before the deadline → Return filed → Ledger reconciled at least monthly
>
> Want the CSV, SQL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Keep display names identical across CSV and JSON; document normalized SQL identifiers.
- Use `relation` for anything that points at another table, `text` only for free text.
- Money fields are `currency`, never `text`. Dates are `date`, never free text.
- Record the rate that was actually applied, not the rate you expected. They are not always
  the same.
- Link `Transaction Reference` to the expense or payment that carried the deduction. An
  unlinked deduction is the first thing a reviewer asks about.
- Reconcile at least monthly, even when the return is quarterly. The monthly check is what
  makes the quarterly filing boring.
- If the user requests an example row, keep it obviously fake so nobody imports it as real data.

## Limitations

- Empty template only. It does not compute TDS, deposit anything or file anything.
- It does not determine the applicable rate, does not file returns, and it is not tax advice.
  Rates and deadlines vary by country and change.
- It does not know the payment thresholds, the higher-rate conditions or the PAN exceptions.
  Those come from a qualified tax professional.
- Notion relations need both databases imported before the link column resolves.
- Select options are a starting set. Rename them to match how the business talks.
- No automation, reminders or sync. Those need the integration layer.
- Legal, tax and HR review is still required before this drives real decisions.

## Security & Safety Notes

- Never fill in real names, payee PANs, bank details or challan data. Placeholders only.
- Payee PAN data is sensitive. Collect only what the return needs, and mask it elsewhere.
- Label example rows as synthetic, and keep account numbers masked.
- Local reads, generation commands, and validation are part of a requested artifact build.
  External writes, messages, provisioning, and publication require authorization for that
  action and target; existing explicit authorization does not need to be repeated.
- If the user pastes real payee or employee data, minimize repetition, generate empty templates and recommend the host’s privacy controls; do not claim deletion from service storage.
- A missed deposit or a wrong rate needs a qualified tax professional before anything is
  filed or paid.

## Common Pitfalls

- **Problem:** a static mapping is described as a completed workspace build.
  **Solution:** deliver manual mappings without a connection; claim a live change only
  after the authorized tool operation succeeds.
- **Problem:** asked all six questions in one message.
  **Solution:** ask one, wait, and drop any the first answer already covered.
- **Problem:** the deduction was recorded but the deposit challan never attached.
  **Solution:** leave `Deposit Date` empty rather than guessing it, and set `Status` to
  `Blocked` until the challan exists.
- **Problem:** `Amount Deposited` is copied from the challan for one payee onto several rows.
  **Solution:** this table’s Amount Deposited is only the documented allocation to this deduction. Maintain the actual challan total once in a separate approved deposit register and reconcile the sum of unique allocations; never repeat the whole total or invent an untyped summary row.
- **Problem:** the ledger reconciliation is marked `Reconciled` with a variance amount.
  **Solution:** a non-zero variance is `Variance`, not `Reconciled`, until it is explained.
- **Problem:** all four artifacts drift apart.
  **Solution:** derive all four from the field list in this file, never by hand.
- **Problem:** Notion import shows every column as Text.
  **Solution:** that is expected. Apply the property mapping table once, after import.

## Related Skills

- @accounting-audit-system-builder - routes to this skill and the other accounting modules.
- @expense-accounting - the expense and payment rows that carry the deduction.
- @salary-wage-accounting - the source of salary TDS for the period.
- @payment-accounting - the net payment actually released after the deduction.
- @monthly-closing-statements - closes the payable account the deposit clears.

## Reusable Prompt

```
I want to set up tax deducted at source, deposited on time, filed and reconciled to the ledger for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema and a Notion property mapping. Data only.
```

## Reconciliation boundaries

All names, rates, periods and dates above are synthetic documentation values; 10%
is arithmetic input, not an applicable TDS rate, and deposit/return dates do not
establish statutory timeliness or successful acceptance. Record country, fiscal
period, currency, applicable legal section/rate source and actual verified deadline
from the responsible tax professional when configuring real use. Monthly reconciliation
is a suggested internal control, not a universal filing obligation. No tax advice,
filing or payment was performed.

One row is one deduction/payee. Define variance direction explicitly: here deduction
minus allocated deposit = pending amount, so 3250 − 2925 = 325. Keep ledger variance
separate if it compares a different basis. Partial/multiple challan allocations need
a separate allocation relation; the single reference cannot model them completely.
Unknown amounts stay null/blank, never zero. Text IDs are supplied stable references.
Notion Number fields do not enforce cross-field Done/Reconciled checks or compute
variance automatically; implement validation and receipt verification before marking
complete. SQL/JSON/CSV are templates, not an executed or reconciled ledger.
