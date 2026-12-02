# Conteúdo modularizado

| Within Limit | Select (add options after import) | Convert to Select, add options: "Yes", "No" |
| Custodian | Text | Leave as Text |
| Supporting Document | Select (add options after import) | Convert to Select, add options: "Bill/Invoice", "Receipt Note", "Wage Sheet", "Rent Record", "Payment Voucher", "Other" |
| Document Reference | Text | Leave as Text |
| Voucher Number | Text | Leave as Text |
| Approved By | Text | Leave as Text |
| Physical Count Date | Date | Convert to Date |
| Physical Count | Number (format: currency) | Convert to Number, set format to Currency |
| Count Variance | Number (format: currency) | Convert to Number, set format to Currency |
| Variance Status | Select (add options after import) | Convert to Select, add options: "Not counted", "Matched", "Short", "Over", "Under Investigation" |
| Investigation Notes | Text | Leave as Text |
| Ledger Account | Text | Leave as Text |
| Entry Verified | Select (add options after import) | Convert to Select, add options: "Not started", "In progress", "Blocked", "Done", "Cancelled" |
| Notes | Text | Leave as Text |
| Petty Cash ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`, and anything pointing at another table stays `relation`.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Entry Number | `text` | `VARCHAR(255)` | `string` | Text | `PC-2026-0188` |
| 2 | Entry Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-31` |
| 3 | Entry Type | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Count` |
| 4 | Payee | `text` | `VARCHAR(255)` | `string` | Text | `Several payees` |
| 5 | Purpose | `text` | `VARCHAR(255)` | `string` | Text | `Courier and postage paid from the float during August` |
| 6 | Cash Out | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `7250.00` |
| 7 | Cash In | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `7000.00` |
| 8 | Running Cash Balance | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `2250.00` |
| 9 | Cash Limit | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `10000.00` |
| 10 | Within Limit | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Yes` |
| 11 | Custodian | `text` | `VARCHAR(255)` | `string` | Text | `Rohit Menon` |
| 12 | Supporting Document | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Bill/Invoice` |
| 13 | Document Reference | `text` | `VARCHAR(255)` | `string` | Text | `BILL-4471` |
| 14 | Voucher Number | `text` | `VARCHAR(255)` | `string` | Text | `VCH-2026-1044` |
| 15 | Approved By | `text` | `VARCHAR(255)` | `string` | Text | `Ananya Rao` |
| 16 | Physical Count Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-31` |
| 17 | Physical Count | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `2100.00` |
| 18 | Count Variance | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `150.00` |
| 19 | Variance Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Short` |
| 20 | Investigation Notes | `long_text` | `TEXT` | `string` | Text | `Count 150.00 short of the register; a courier bill of that amount may have been entered but not paid. Under investigation with the approver.` |
| 21 | Ledger Account | `text` | `VARCHAR(255)` | `string` | Text | `Petty Cash` |
| 22 | Entry Verified | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `In progress` |
| 23 | Notes | `long_text` | `TEXT` | `string` | Text | `Count sheet CNT-2026-08-31 signed by custodian and approver; replenishment drawn from bank on 01 Aug.` |
| 24 | Petty Cash ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

## Select Options

**Entry Type**

```
Payment | Replenishment | Receipt | Count
```
**Within Limit**

```
Yes | No
```
**Supporting Document**

```
Bill/Invoice | Receipt Note | Wage Sheet | Rent Record | Payment Voucher | Other
```
**Variance Status**

```
Not counted | Matched | Short | Over | Under Investigation
```
**Entry Verified**

```
Not started | In progress | Blocked | Done | Cancelled
```

## Relations

Link fields: none

`Custodian`, `Payee` and `Document Reference` are free text. The petty cash register is
deliberately standalone; it is the cash side of `day-book` and the evidence side of
`expense-accounting`, and both of those reference it rather than the other way round.

## Examples

**Prompt**

```
Petty cash keeps running out before the month ends and we never know by how much.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Who holds it, and is there a limit?
> **A:** Our admin. There is a limit, I think, but nobody checks it.
>
> **Q:** How often is it counted?
> **A:** At month end, by me.
>
> **Q:** Voucher each time?
> **A:** For most of it. Some are just small.

**Recommended next step** - offered, not built:

> One imprest register with a named custodian, a fixed float, a running balance on every entry, a supporting document type on every payment, and a count line that closes the register against the physical money.
>
> Workflow: Voucher and document checked and approved → Payment made → Running balance updated → Replenishment raised separately → Physical count → Variance recorded and investigated
>
> Want the CSV, SQL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Reconcile on the fixed identity: opening cash + receipts and replenishment - payments =
  closing cash. Compute it at every count, not at year end.
- Keep the running balance under the limit. A float that is topped up only when it is empty
  is a float that is out of control; `Within Limit` = `No` means investigate a negative balance or excess over the float; replenishment requires a separate approved request.
- The limit is on the float. `Within Limit` tests whether the balance is between zero and the agreed float; it is not a replenishment trigger, not a reason to
  stop recording the payment.
- Record replenishments as their own entry type. A replenishment mixed into a payment
  hides the expense.
- Never adjust the register to match the money. Record the variance, set the status, and
  write the investigation down in `Investigation Notes`.
- Count the cash with someone other than the custodian where you can. It costs nothing and
  it changes the conversation.
- Keep display names identical across CSV and JSON; document normalized SQL identifiers.
- Use `relation` for anything that points at another table, `text` only for free text.
- Money fields are `currency`, never `text`. Dates are `date`, never free text.
- If the user requests an example row, keep it obviously fake so nobody imports it as real data.

## Limitations

- Empty template only. It does not hold, disburse or approve cash, and it does not connect
  to a till or a bank.
- The count is periodic by design, not optional. A register with no count is a diary, and
  the day the count is skipped is the day a shortage becomes invisible.
- The count fields stay empty until the count happens; `Variance Status` is what carries the
  state in the meantime. Do not fill a count in advance to make the row look complete.
- A variance is a record, not a conclusion. Only a human can decide whether it is a
  counting error, a timing difference or a loss.
- Where the tax rules do not allow a particular internal document, an internal document is
  not acceptable evidence. Check the local position.
- Notion relations do not apply here - there are no relations to set up.
- Select options are a starting set. Rename them to match how the business talks.
- No automation, reminders or sync. Those need the integration layer.
- Legal, tax and HR review is still required before this drives real decisions.

## Security & Safety Notes

- Never fill in real custodian names, salary figures or cash amounts. Placeholders only.
- Label example rows as synthetic.
- Petty cash is the highest-risk line in a small business for skimming. Do not paste real
  count sheets, custodian details or incident notes into a chat.
- A shortage is a matter for a human conversation, not a spreadsheet correction. Never
  suggest adjusting the register to make a variance disappear.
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
- **Problem:** the custodian counts their own cash and signs it off.
  **Solution:** a second person at the count. Also retain approval, custody, voucher and access controls.
- **Problem:** a shortage is fixed by editing the running balance.
  **Solution:** record the variance, set `Short` or `Under Investigation`, and document it.
- **Problem:** replenishments are entered as payments.
  **Solution:** use `Replenishment` as the entry type so the expense stays visible.
- **Problem:** a payment is recorded with no supporting document type.
  **Solution:** `Supporting Document` is required - the options exist because these
  documents are acceptable where the tax rules allow, and only there.
- **Problem:** the count is compared against a payment row instead of a count row.
  **Solution:** put the period's totals on a `Count` row and compare the register there, or
  the two sides of the identity are measured on different rows.
- **Problem:** all four artifacts drift apart.
  **Solution:** derive all four from the field list in this file, never by hand.
- **Problem:** Notion import shows every column as Text.
  **Solution:** that is expected. Apply the property mapping table once, after import.

## Related Skills

- @accounting-audit-system-builder - routes to this skill and the other 15 modules.
- @day-book - the daily cash book the float is counted into.
- [payment-accounting](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/payment-accounting/SKILL.md) - the replenishment, when it is made from bank.
- @expense-accounting - where the expenses paid from the float are classified.
- @source-document-filing - where the supporting documents behind each entry are held.
- @salary-wage-accounting - wage sheets are one of the acceptable petty cash documents.
- @receipt-accounting - cash received into the float, if the business does that.
- @monthly-closing-statements - where the counted balance is proved at period end.
- @audit-preparation - count sheets and custodian sign-off are audit-trail items.
- @inventory-stock-reconciliation - the same count-and-investigate discipline applied to stock.
- @party-ledger-reconciliation - proves payee balances where the float paid a supplier.

## Reusable Prompt

```
I want to set up petty cash management for my company - a fixed imprest float, a named
custodian, a supporting document on every payment, and a physical count reconciled to the
register.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema and a Notion property mapping. Data only.
```

## Register calculation limits

Count entries are reconciliation snapshots, never additional cash movements: repeating period totals in a posting count row would double-count them. Record opening cash explicitly in configuration or an opening row, and specify the count period and currency. In the synthetic example, opening cash is 2,500, receipts 7,000 and payments 7,250, so closing cash is 2,250; its count row must have zero Cash In and Cash Out. Define Count Variance as register balance minus physical count (positive Short, negative Over). A discrepancy is investigated before an approved correcting transaction, retaining the original audit trail.

The DDL and schema do not enforce arithmetic, select vocabularies, cross-row balance or approvals; `updated_at DEFAULT NOW()` only initializes a value and needs an update mechanism. JSON date formats require format validation. The referenced shared contract/import renderer is not bundled here; verify availability or deliver the inline mapping manually. These templates do not enforce financial controls.
