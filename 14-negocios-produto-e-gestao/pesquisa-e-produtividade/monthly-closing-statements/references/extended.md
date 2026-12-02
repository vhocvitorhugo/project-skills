# Conteúdo modularizado

}
```

```markdown
| CSV column | Notion property | Set after import |
|---|---|---|
| Closing Number | Title | Use as the database title |
| Period Start | Date | Convert to Date |
| Period End | Date | Convert to Date |
| Entries Completed | Select (add options after import) | Convert to Select, add options: "Complete", "Incomplete", "Blocked" |
| Cash Reconciled | Select (add options after import) | Convert to Select, add options: "Yes", "No", "Pending" |
| Bank Reconciled | Select (add options after import) | Convert to Select, add options: "Yes", "No", "Pending" |
| Party Ledgers Reconciled | Select (add options after import) | Convert to Select, add options: "Yes", "No", "Pending" |
| Inventory Reconciled | Select (add options after import) | Convert to Select, add options: "Yes", "No", "Pending" |
| TDS Reconciled | Select (add options after import) | Convert to Select, add options: "Yes", "No", "Pending" |
| Other Statutory Liabilities Reconciled | Select (add options after import) | Convert to Select, add options: "Yes", "No", "Pending" |
| Receivables Reviewed | Select (add options after import) | Convert to Select, add options: "Yes", "No", "Pending" |
| Payables Reviewed | Select (add options after import) | Convert to Select, add options: "Yes", "No", "Pending" |
| Depreciation Recorded | Number (format: currency) | Convert to Number, set format to Currency |
| Accruals & Prepayments Reviewed | Select (add options after import) | Convert to Select, add options: "Yes", "No", "Pending" |
| VAT/Tax Account Reviewed | Select (add options after import) | Convert to Select, add options: "Yes", "No", "Pending" |
| Trial Balance Prepared | Select (add options after import) | Convert to Select, add options: "Yes", "No", "Pending" |
| Financial Statements Prepared | Select (add options after import) | Convert to Select, add options: "Yes", "No", "Pending" |
| Revenue | Number (format: currency) | Convert to Number, set format to Currency |
| Gross Profit | Number (format: currency) | Convert to Number, set format to Currency |
| Net Profit/Loss | Number (format: currency) | Convert to Number, set format to Currency |
| Receivables Outstanding | Number (format: currency) | Convert to Number, set format to Currency |
| Payables Outstanding | Number (format: currency) | Convert to Number, set format to Currency |
| Working Capital | Number (format: currency) | Convert to Number, set format to Currency |
| Cash Flow Position | Number (format: currency) | Convert to Number, set format to Currency |
| Financial Position | Text | Leave as Text |
| Open Adjustments | Number | Convert to Number |
| Closing Date | Date | Convert to Date |
| Prepared By | Text | Leave as Text |
| Reviewed By | Text | Leave as Text |
| Status | Select (add options after import) | Convert to Select, add options: "Not started", "In progress", "Blocked", "Done", "Cancelled" |
| Notes | Text | Leave as Text |
| Closing ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`,
and anything pointing at another table stays `relation`.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Closing Number | `text` | `VARCHAR(255)` | `string` | Text | `CL-2026-08` |
| 2 | Period Start | `date` | `DATE` | `string, format: date` | Date | `2026-08-01` |
| 3 | Period End | `date` | `DATE` | `string, format: date` | Date | `2026-08-31` |
| 4 | Entries Completed | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Complete` |
| 5 | Cash Reconciled | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 6 | Bank Reconciled | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 7 | Party Ledgers Reconciled | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 8 | Inventory Reconciled | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 9 | TDS Reconciled | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 10 | Other Statutory Liabilities Reconciled | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 11 | Receivables Reviewed | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 12 | Payables Reviewed | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 13 | Depreciation Recorded | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `48200.00` |
| 14 | Accruals & Prepayments Reviewed | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 15 | VAT/Tax Account Reviewed | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 16 | Trial Balance Prepared | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 17 | Financial Statements Prepared | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 18 | Revenue | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `4820000.00` |
| 19 | Gross Profit | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `1542400.00` |
| 20 | Net Profit/Loss | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `612000.00` |
| 21 | Receivables Outstanding | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `486200.00` |
| 22 | Payables Outstanding | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `394800.00` |
| 23 | Working Capital | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `(blank - requires current assets minus current liabilities)` |
| 24 | Cash Flow Position | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `1284500.00` |
| 25 | Financial Position | `long_text` | `TEXT` | `string` | Text | `Solvent, working capital thin against a 42 day collection cycle.` |
| 26 | Open Adjustments | `number` | `NUMERIC` | `number` | Number | `3` |
| 27 | Closing Date | `date` | `DATE` | `string, format: date` | Date | `2026-09-05` |
| 28 | Prepared By | `text` | `VARCHAR(255)` | `string` | Text | `Ananya Rao` |
| 29 | Reviewed By | `text` | `VARCHAR(255)` | `string` | Text | `Vikram Singh` |
| 30 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `In progress` |
| 31 | Notes | `long_text` | `TEXT` | `string` | Text | `Three accruals still open; statements marked draft until cleared.` |
| 32 | Closing ID | `id` | `BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

## Select Options

**Entries Completed**

```
Complete | Incomplete | Blocked
```
**Cash Reconciled**

```
Yes | No | Pending
```
**Bank Reconciled**

```
Yes | No | Pending
```
**Party Ledgers Reconciled**

```
Yes | No | Pending
```
**Inventory Reconciled**

```
Yes | No | Pending
```
**TDS Reconciled**

```
Yes | No | Pending
```
**Other Statutory Liabilities Reconciled**

```
Yes | No | Pending
```
**Receivables Reviewed**

```
Yes | No | Pending
```
**Payables Reviewed**

```
Yes | No | Pending
```
**Accruals & Prepayments Reviewed**

```
Yes | No | Pending
```
**VAT/Tax Account Reviewed**

```
Yes | No | Pending
```
**Trial Balance Prepared**

```
Yes | No | Pending
```
**Financial Statements Prepared**

```
Yes | No | Pending
```
**Status**

```
Not started | In progress | Blocked | Done | Cancelled
```

## Relations

Link fields: none

## Examples

**Prompt**

```
Month-end takes us ten days and we still find mistakes in the numbers afterwards.
```

**Context first** - one question per message, nothing already answered:

> **Q:** What does the close involve today?
> **A:** Sales and purchase entries, then a trial balance and a profit and loss statement.
>
> **Q:** Which part takes the time?
> **A:** Reconciling the bank and chasing the party balances.
>
> **Q:** Who reviews the finished pack?
> **A:** Nobody. It goes to the accountant and he sends it back a week later.

**Recommended next step** - offered, not built:

> One closing record per month that carries every reconciliation as an explicit answer before any statement is drawn, then the period figures and a short written read on the position, so the close is repeatable and the next person can see what was still open.
>
> Workflow: Sales and purchase entries completed → Receipts and payments completed → Cash and bank reconciled → Party ledgers reconciled → Inventory reconciled → Statutory liabilities reconciled → Receivables and payables reviewed → Depreciation and adjustments recorded → Trial balance prepared → Statements prepared → Period analysed
>
> Want the CSV, SQL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Keep display names identical across CSV and JSON; document normalized SQL identifiers.
- Use `relation` for anything that points at another table, `text` only for free text.
- Money fields are `currency`, never `text`. Dates are `date`, never free text.
- If the user requests an example row, keep it obviously fake so nobody imports it as real data.
- Answer the reconciliation gates in order and leave anything unproven at `Pending`.
  A month that closes on a pending reconciliation is a month that gets reopened.
- Keep the analysis in words as well as numbers. Revenue and profit are already in the
  trial balance; the value is in the one sentence on the position that follows from them.
- Compare the month's figures with the previous one before signing off. A movement with
  no explanation is a question, not a result.

## Limitations

- Empty template only. It does not post entries, reconcile accounts, or produce a trial
  balance, profit and loss account or balance sheet. The accounting package does that.
- The reconciliations are the substance and they happen in the books, not in this record.
  What this tracks is whether each one was done, by when, and what was still open.
- The template cannot enforce gates by itself. Treat every pending required gate as
  blocking and keep the record out of `Done` until the gate passes.
- Unresolved material reconciliations require the approved close-policy disposition - but this skill does
  not close periods, file returns or sign anything.
- It does not compute tax, and the amounts it holds are the ones the business enters.
- Notion relations need both databases imported before the link column resolves.
- Select options are a starting set. Rename them to match how the business talks.
- No automation, reminders or sync. Those need the integration layer.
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
- A closing record carries the whole financial position of the business. Treat it as
  sensitive, keep it access-limited, and never paste live balances into a shared chat.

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
- **Problem:** statements marked done while the bank is unreconciled.
  **Solution:** a period is not closed until every gate reads `Yes`. Draft the statements
  if you must, but keep the record open.


See the [Related Skills](references/related-skills.md) reference for the full guidance.


### Measurement and contract limits

Working capital means current assets less current liabilities, not receivables minus payables; those two balances alone are insufficient. Define reporting currency, entity, accounting basis, gross/net profit treatment and whether Cash Flow Position is a balance or period flow. Unknown numeric data must stay omitted/null under an explicitly nullable contract, never zero or the string Unknown. TDS/VAT are jurisdiction-specific; allow an explicitly approved N/A disposition where a gate does not apply.

The templates are not equivalent enforced validators. Add confirmed select enums/checks, period_end >= period_start, nonnegative integer adjustment count and a reviewed Done-state rule; SQL updated_at needs an application update/trigger. Preserve signed balances where credit/debit conventions require them. A reconciliation checkbox is an assertion requiring supporting evidence and reviewer sign-off, not proof of accuracy. No books, accounting decision or close was performed.
