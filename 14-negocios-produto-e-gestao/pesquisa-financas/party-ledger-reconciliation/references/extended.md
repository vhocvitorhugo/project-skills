# Conteúdo modularizado

| Adjustment Required | Select (add options after import) | Convert to Select, add options: "Yes", "No" |
| Adjustment Entry | Text | Leave as Text |
| Adjustment Date | Date | Convert to Date |
| Adjusted By | Text | Leave as Text |
| Reconciliation Frequency | Select (add options after import) | Convert to Select, add options: "Monthly", "Quarterly", "Half-Yearly", "Annual" |
| Reviewed By | Text | Leave as Text |
| Status | Select (add options after import) | Convert to Select, add options: "Not started", "In progress", "Blocked", "Done", "Cancelled" |
| Notes | Text | Leave as Text |
| Reconciliation ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`,
and anything pointing at another table stays `relation`.

## Reconciliation evidence and grain

Confirm currency, account/party identity, as-of date and one consistent debit/credit sign convention before comparison. Synthetic difference = 486,200 - 471,200 = 15,000 after both statements are normalized to the same perspective. A balance difference does not by itself prove the advance is its cause. Trace individual items and timing evidence; a missing-item count is not a money amount. The example counts are historical investigated counts, not outstanding unresolved counts; the note must identify which items remain. Rename/add separate outstanding count fields if needed. Never force an adjustment solely to make a difference zero; timing differences may need no book entry.

Preserve reconciliation IDs as stable strings, use Reconciliation Number as Notion Title and enforce party/account/currency/period grain. Unknown numeric balances use SQL NULL / JSON null / empty CSV cells with an explicit missing-data state, never zero or the word Unknown in a numeric column. Field Reference types denote non-null values. A proposed adjustment date/user is not evidence it was posted; distinguish proposed, approved and booked status with actual entry reference. Confirmations, actual postings and resolved differences require separate evidence before Done. updated_at needs explicit application/trigger maintenance. Escape formula-leading text in spreadsheet exports while preserving original source identifiers separately.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Reconciliation Number | `text` | `VARCHAR(255)` | `string` | Title | `REC-2026-0044` |
| 2 | Period Start | `date` | `DATE` | `string, format: date` | Date | `2026-08-01` |
| 3 | Period End | `date` | `DATE` | `string, format: date` | Date | `2026-08-31` |
| 4 | Party Type | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Customer/Debtor` |
| 5 | Party Name | `text` | `VARCHAR(255)` | `string` | Text | `Greyson Foods` |
| 6 | Party PAN/VAT | `text` | `VARCHAR(255)` | `string` | Text | `SYNTHETIC-TAX-ID` |
| 7 | Ledger Balance | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `486200.00` |
| 8 | Statement Balance | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `471200.00` |
| 9 | Difference | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `15000.00` |
| 10 | Missing Invoices | `number` | `NUMERIC` | `number` | Number | `1` |
| 11 | Missing Receipts/Payments | `number` | `NUMERIC` | `number` | Number | `2` |
| 12 | Duplicate Entries | `number` | `NUMERIC` | `number` | Number | `3` |
| 13 | Credit/Debit Notes | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `4500.00` |
| 14 | Unadjusted Advances | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `15000.00` |
| 15 | Confirmation Sent | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 16 | Confirmation Date | `date` | `DATE` | `string, format: date` | Date | `2026-09-03` |
| 17 | Confirmation Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Partially Confirmed` |
| 18 | Difference Reason | `text` | `VARCHAR(255)` | `string` | Text | `Advance held in our books but not credited by the party` |
| 19 | Adjustment Required | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 20 | Adjustment Entry | `text` | `VARCHAR(255)` | `string` | Text | `ADJ-2026-0118` |
| 21 | Adjustment Date | `date` | `DATE` | `string, format: date` | Date | `2026-09-05` |
| 22 | Adjusted By | `text` | `VARCHAR(255)` | `string` | Text | `Sneha Iyer` |
| 23 | Reconciliation Frequency | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Monthly` |
| 24 | Reviewed By | `text` | `VARCHAR(255)` | `string` | Text | `Vikram Singh` |
| 25 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `In progress` |
| 26 | Notes | `long_text` | `TEXT` | `string` | Text | `2 missing receipts, 3 duplicate entries and a 4500.00 credit note cleared on both sides; difference matches the unadjusted advance, adjustment raised and pending review.` |
| 27 | Reconciliation ID | `id` | `VARCHAR(255) PRIMARY KEY` | `string` | Text (preserve source ID) | `REC-ID-0044` |

## Select Options

**Party Type**

```
Customer/Debtor | Supplier/Creditor | Employee | Bank | Other
```
**Confirmation Sent**

```
Yes | No | Not Required
```
**Confirmation Status**

```
Not Sent | Sent | Confirmed | Partially Confirmed | Disputed | No Response
```
**Adjustment Required**

```
Yes | No
```
**Reconciliation Frequency**

```
Monthly | Quarterly | Half-Yearly | Annual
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
Our biggest customer says we owe them less than our books show and we cannot prove either figure.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many parties need this?
> **A:** Four customers and eleven suppliers.
>
> **Q:** Do you get statements from them?
> **A:** Only from the big ones, and they are often months old.
>
> **Q:** Who passes the correction entry?
> **A:** Our accountant, after I send her the working.

**Recommended next step** - offered, not built:

> One reconciliation record per party per period, holding the ledger balance, the statement balance, the difference, the reason for it and the adjustment entry that clears it.
>
> Workflow: Ledger balance agreed → Statement requested → Difference investigated → Confirmation sent → Adjustment passed
>
> Want the CSV, SQL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Keep display names identical across CSV and JSON; document normalized SQL identifiers.
- Use `relation` for anything that points at another table, `text` only for free text.
- Money fields are `currency`, never `text`. Dates are `date`, never free text.
- Never pass an adjustment entry while the difference is still unexplained. Record the reason first.
- Reconcile high-value parties monthly even when the rest can wait a quarter.
- If the user requests an example row, keep it obviously fake so nobody imports it as real data.

## Limitations

- Empty template only. It does not compute balances, post entries or contact parties.
- It does not send balance confirmations and it does not chase a statement. Those are people tasks.
- A clean reconciliation is not proof the party agrees. That is what the confirmation fields are for.
- Notion relations need both databases imported before the link column resolves.
- Select options are a starting set. Rename them to match how the business talks.
- No automation, reminders or sync. Those need the integration layer.
- Does not give tax, audit or legal advice.

## Security & Safety Notes

- Never fill in real names, PAN numbers, bank details or customer data. Placeholders only.
- Label example rows as synthetic, and keep party tax identifiers masked until needed.
- Local reads, generation commands, and validation are part of a requested artifact build.
  External writes, messages, provisioning, and publication require authorization for that
  action and target; existing explicit authorization does not need to be repeated.
- If the user pastes real customer or supplier data, minimize further exposure, keep output templates empty and do not claim deletion from conversation or provider storage.
- Adjustments and disputed balances need a qualified human reviewer before anything is acted
  on.

## Common Pitfalls

- **Problem:** a static mapping is described as a completed workspace build.
  **Solution:** deliver manual mappings without a connection; claim a live change only
  after the authorized tool operation succeeds.
- **Problem:** asked all six questions in one message.
  **Solution:** ask one, wait, and drop any the first answer already covered.
- **Problem:** the difference is zero, so the record is marked Done without a review.
  **Solution:** a nil difference still needs a named reviewer and a reason recorded.
- **Problem:** an unexplained difference gets closed by writing off the balance.
  **Solution:** write-offs are adjustments with their own evidence. Record the reason, not just
  the correction.
- **Problem:** built a full system when one table was asked for.
  **Solution:** build what was requested; mention the parent skill separately.
- **Problem:** all four artifacts drift apart.
  **Solution:** derive all four from the field list in this file, never by hand.
- **Problem:** Notion import shows every column as Text.
  **Solution:** that is expected. Apply the property mapping table once, after import.

## Related Skills

- @accounting-audit-system-builder - routes to this skill and the other accounting modules.
- @sales-accounting - raises the invoices that make up the debtor balance.
- @receipt-accounting - records the receipts that should clear that balance.
- @credit-cycle-analysis - reads the aging that tells you which parties to chase first.
- @monthly-closing-statements - pulls the ledger totals this reconciliation compares against.

## Reusable Prompt

```
I want to set up customer and supplier balances proved against statements, differences found and adjustment entries passed for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema and a Notion property mapping. Data only.
```
