# Conteúdo modularizado

| Notes | Text | Leave as Text |
| Payment ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`, and anything pointing at another table stays `relation`.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Payment Number | `text` | `VARCHAR(255)` | `string` | Text | `PAY-2026-0288` |
| 2 | Payment Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-20` |
| 3 | Paid To | `text` | `VARCHAR(255)` | `string` | Text | `Bluepeak Supplies` |
| 4 | Purpose | `text` | `VARCHAR(255)` | `string` | Text | `Settlement of INV-8841` |
| 5 | Payment Mode | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Bank Transfer` |
| 6 | Cash/Bank Account | `text` | `VARCHAR(255)` | `string` | Text | `HDFC Current ****0042` |
| 7 | Reference (Cheque/UTR/ID) | `text` | `VARCHAR(255)` | `string` | Text | `UTR-2026-0912` |
| 8 | Gross Amount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `97597.50` |
| 9 | TDS Rate % | `number` | `NUMERIC` | `number` | Number | `2.5` |
| 10 | TDS Deducted | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `2439.94` |
| 11 | Net Amount Paid | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `95157.56` |
| 12 | TDS Payable Ledger | `text` | `VARCHAR(255)` | `string` | Text | `TDS Payable - Contractors` |
| 13 | Purchase Invoice Allocated | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `PUR-2026-0041` |
| 14 | Advance Adjusted | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `12000.00` |
| 15 | Voucher Number | `text` | `VARCHAR(255)` | `string` | Text | `VCH-2026-1031` |
| 16 | Voucher Type | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Payment Voucher` |
| 17 | Recipient Acknowledgement Ref | `text` | `VARCHAR(255)` | `string` | Text | `ACK-BPS-8841` |
| 18 | Approved By | `text` | `VARCHAR(255)` | `string` | Text | `Vikram Singh` |
| 19 | Ledger Account | `text` | `VARCHAR(255)` | `string` | Text | `Bank - HDFC Current` |
| 20 | Source Document | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `DOC-2026-0442` |
| 21 | Reconciliation Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Reconciled` |
| 22 | Entry Verified | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Done` |
| 23 | Notes | `long_text` | `TEXT` | `string` | Text | `TDS deducted at 2.5% of the illustrative gross base and carried to the TDS register; 12000.00 of the settlement adjusts the earlier advance.` |
| 24 | Payment ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

## Select Options

**Payment Mode**

```
Cash | Bank Transfer | Cheque | Digital Payment
```
**Voucher Type**

```
Payment Voucher | Recipient Acknowledgement | Bank Advice | None Available
```
**Reconciliation Status**

```
Unreconciled | Reconciled | Difference
```
**Entry Verified**

```
Not started | In progress | Blocked | Done | Cancelled
```

## Relations

Link fields: `Purchase Invoice Allocated`, `Source Document`

`Purchase Invoice Allocated` points at the purchase book, so the payment and the bill it
settles sit on one row. `Source Document` points at the filing register, so the invoice or
bill behind the payment is retrievable. A payment allocated to an invoice still needs
`Voucher Type` - allocation proves what it was for, not that it was evidenced.

## Examples

**Prompt**

```
We pay suppliers on the last day of the month and nobody can show the TDS we deducted.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many payments in a month?
> **A:** Sixty, maybe seventy.
>
> **Q:** Is a voucher always raised?
> **A:** No. For a few we just have an email saying the money went.
>
> **Q:** TDS - filed how often?
> **A:** Once a quarter, at the end.

**Recommended next step** - offered, not built:

> One payment record carrying the payee, the purpose, the mode, gross less TDS as the net paid, the invoice it clears and the evidence reference - and where no voucher exists, record the recipient's acknowledgement instead of leaving the evidence blank.
>
> Workflow: Bill or bill received → Purpose and approval confirmed → TDS applied → Voucher or recipient acknowledgement recorded → Payment made and reconciled to bank
>
> Want the CSV, SQL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Keep the arithmetic visible: gross amount - TDS deducted = net amount paid, every row.
  Where it does not hold, the row is still open.
- `Advance Adjusted` is a reclassification, not a second deduction. It is the part of the
  settlement that comes off an advance already carried in the books, so net amount paid is
  still gross amount less TDS deducted.
- Set `Voucher Type` on every payment. `None Available` is a legitimate answer; a blank is
  not. If it is an acknowledgement, put its reference in
  `Recipient Acknowledgement Ref`.
- Have a qualified accountant confirm the jurisdiction-specific withholding event and timing, which can precede payment; do not defer recognition until filing. Carry it to a named payable
  ledger so the TDS return can be built from the register.
- Record the payment mode and the bank reference on every row. That pair is what
  reconciliation is run on.
- Record `Cash/Bank Account` masked - the bank and the last four digits is all a register
  needs, and the full number is what turns a register into a target.
- Keep display names identical across CSV and JSON; document normalized SQL identifiers.
- Use `relation` for anything that points at another table, `text` only for free text.
- Money fields are `currency`, never `text`. Dates are `date`, never free text.
- If the user requests an example row, keep it obviously fake so nobody imports it as real data.

## Limitations

- Empty template only. It does not move money, approve payments or file returns.
- The TDS rate and section are the user's call and change with the law. Nothing here is tax
  advice; a qualified accountant confirms the rate, the base and the due date.
- Recipient acknowledgements are weaker evidence than a voucher. Record them honestly
  rather than presenting one as the other.
- Notion relations need both databases imported before the link column resolves.
- Select options are a starting set. Rename them to match how the business talks.
- No automation, reminders or sync. Those need the integration layer.
- Does not connect to a bank feed or initiate a payment.
- Legal, tax and HR review is still required before this drives real decisions.

## Security & Safety Notes

- Never fill in real payee bank details, PAN numbers or vendor financials. Placeholders only.
- Label example rows as synthetic, and keep bank details masked.
- A payments register is sensitive. Do not paste live UTR references, cheque images or
  recipient bank details into a chat.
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
- **Problem:** a receipt note is used as the voucher for every payment.
  **Solution:** that is not evidence of payment. Capture the recipient's acknowledgement
  as its own `Voucher Type` with its own reference.
- **Problem:** TDS is worked out at filing time, so the payable never ties to the register.
  **Solution:** apply the accountant-confirmed legal withholding event, name the payable ledger, and reconcile on the agreed schedule.
- **Problem:** net paid does not equal gross less TDS.
  **Solution:** the payment is unreconciled. Fix it before the row is marked `Done`.
- **Problem:** all four artifacts drift apart.
  **Solution:** derive all four from the field list in this file, never by hand.
- **Problem:** Notion import shows every column as Text.
  **Solution:** that is expected. Apply the property mapping table once, after import.

## Related Skills

- @accounting-audit-system-builder - routes to this skill and the other 15 modules.
- @purchase-accounting - the invoice side of `Purchase Invoice Allocated`.
- @receipt-accounting - the other half of the cash and bank movement.
- @tds-booking-payment - takes the deducted TDS through to the return.
- @source-document-filing - holds the `Source Document` target.
- @expense-accounting - the payments with no supplier invoice behind them.
- @salary-wage-accounting - the other recurring payment run, with its own evidence rules.
- @day-book - the daily book these payments land in.
- @party-ledger-reconciliation - proves the supplier balance after allocation.
- @monthly-closing-statements - where the TDS payable and the vendor balances are proved.
- @audit-preparation - the payment register is a primary audit-trail item.
- @accounting-software-selection - decides which voucher formats the software accepts.

## Reusable Prompt

```
I want to set up payment accounting - every payment, its purpose, its mode, the TDS
deducted, the evidence behind it and its reconciliation to bank - for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema and a Notion property mapping. Data only.
```

## Reconciliation assumptions

The synthetic row now uses 97,597.50 × 2.5% = 2,439.94 after rounding, and 97,597.50 − 2,439.94 = 95,157.56. This is illustrative arithmetic, not a verified tax rate or taxable base. Confirm currency, rounding, tax base, adjustments, advance treatment and whether “gross” means this disbursement or the invoice settlement before using the equation; advances may change actual cash paid. A single invoice field cannot represent split allocations without a separate allocation table. Voucher labels and acknowledgements do not prove authorization or legal evidentiary sufficiency. SQL defaults do not maintain updated_at on update, relation strings are not foreign keys, and `Done`/nonnegative amounts/rounding rules require explicit constraints or application validation. JSON date formats need format-assertion support. Use the field list as a manually validated mapping, not a claim of bundled generation or drift prevention; prevent spreadsheet formula execution in free-text CSV fields for the selected importer.
