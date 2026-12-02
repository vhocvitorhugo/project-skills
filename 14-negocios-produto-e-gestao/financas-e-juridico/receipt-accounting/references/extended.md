# Conteúdo modularizado

```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`, and anything pointing at another table stays `relation`.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Receipt Number | `text` | `VARCHAR(255)` | `string` | Text | `RCP-2026-0312` |
| 2 | Receipt Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-19` |
| 3 | Received From | `text` | `VARCHAR(255)` | `string` | Text | `Greyson Foods` |
| 4 | Receipt Mode | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Bank` |
| 5 | Cash/Bank Account | `text` | `VARCHAR(255)` | `string` | Text | `HDFC Current ****0042` |
| 6 | Reference (Cheque/UTR/ID) | `text` | `VARCHAR(255)` | `string` | Text | `UTR-2026-0819` |
| 7 | Gross Amount Received | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `140000.00` |
| 8 | Receipt Type | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Receivable Collection` |
| 9 | Treats as Sale Income | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `No` |
| 10 | Sales Invoice Allocated | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `SAL-2026-0033` |
| 11 | Amount Allocated | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `130712.40` |
| 12 | Unapplied Amount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `9287.60` |
| 13 | Adjust Against | `text` | `VARCHAR(255)` | `string` | Text | `Customer Advance - Greyson Foods` |
| 14 | Withholding or Collection Tax (Confirmed Treatment) | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `1307.12` |
| 15 | Voucher Number | `text` | `VARCHAR(255)` | `string` | Text | `VCH-2026-1027` |
| 16 | Ledger Account | `text` | `VARCHAR(255)` | `string` | Text | `Bank - HDFC Current` |
| 17 | Source Document | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `DOC-2026-0461` |
| 18 | Reconciliation Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Unreconciled` |
| 19 | Prepared By | `text` | `VARCHAR(255)` | `string` | Text | `Ananya Rao` |
| 20 | Verified By | `text` | `VARCHAR(255)` | `string` | Text | `Sneha Iyer` |
| 21 | Entry Verified | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `In progress` |
| 22 | Notes | `long_text` | `TEXT` | `string` | Text | `Part collected against INV-2026-0733; Tax amount 1307.12 is an illustrative unresolved classification; do not post until the accountant confirms payer withholding versus seller collection; balance held as advance, not income.` |
| 23 | Receipt ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

## Select Options

**Receipt Mode**

```
Cash | Bank | Cheque | Fonepay/QR | Other Digital Payment
```
**Receipt Type**

```
Sale Collection | Receivable Collection | Advance from Customer | Loan Received | Capital Contribution | Other
```
**Treats as Sale Income**

```
Yes | No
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

Link fields: `Sales Invoice Allocated`, `Source Document`

`Sales Invoice Allocated` points at the sales book, so the receipt and the invoice it
clears can be read side by side. `Source Document` points at the filing register, so the
bank advice or receipt voucher is one lookup away. Neither link substitutes for
`Receipt Type` - a receipt can be fully allocated and still be an advance.

## Examples

**Prompt**

```
Money comes in and we post all of it as sales. At month end the numbers never agree
with the bank.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many receipts in a month?
> **A:** About forty.
>
> **Q:** Cash, bank, digital?
> **A:** Mostly bank. Some Fonepay.
>
> **Q:** Do you allocate receipts to invoices?
> **A:** Sometimes. The rest we just leave.

**Recommended next step** - offered, not built:

> One receipt record carrying the mode, the gross received, the receipt type, the invoice it clears and the unapplied balance, and determine income recognition from the confirmed accounting policy and underlying transaction, not the receipt label.
>
> Workflow: Money received → Mode and source recorded → Typed as collection, advance, loan or capital → Allocated to an invoice or held unapplied → Reconciled to bank or cash
>
> Want the CSV, SQL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Never let a receipt become income on the strength of money arriving. Set `Receipt Type`
  first, then `Treats as Sale Income`, then allocate.
- Keep the arithmetic visible: gross received = amount allocated + unapplied amount, every
  row. A row that will not balance means the allocation is still open.
- Distinguish tax withheld by the payer (potential tax receivable/credit) from tax collected by the seller (potential payable). Do not treat these as interchangeable or as an automatic slice remitted from cash received. Confirm the jurisdiction, taxable base, certificate/evidence and accountant-approved reconciliation equation before using the tax field.
- An unapplied amount is a live question, not a rounding item. Carry it forward until it is
  identified as an advance, a loan, capital or an error.
- Record the mode on every receipt. Cash, bank, cheque and digital reconcile through
  different routes and a mixed-up mode is the most common source of differences.
- Record `Cash/Bank Account` masked - the bank and the last four digits is all a register
  needs, and the full number is what turns a register into a target.
- Keep display names identical across CSV and JSON; document normalized SQL identifiers.
- Use `relation` for anything that points at another table, `text` only for free text.
- Money fields are `currency`, never `text`. Dates are `date`, never free text.
- If the user requests an example row, keep it obviously fake so nobody imports it as real data.

## Limitations

- Empty template only. It does not post entries, raise invoices or compute tax.
- The type fields do not decide the accounting treatment for you. The ledger, the tax
  position and the period all matter, and a qualified accountant confirms that.
- Unapplied amounts need a follow-up process. This table records them; it does not chase
  them.
- Notion relations need both databases imported before the link column resolves.
- Select options are a starting set. Rename them to match how the business talks.
- No automation, reminders or sync. Those need the integration layer.
- Does not connect to a bank feed or move money.
- Legal, tax and HR review is still required before this drives real decisions.

## Security & Safety Notes

- Never fill in real names, bank details or customer financials. Placeholders only.
- Label example rows as synthetic, and keep bank details masked.
- A receipt register is a target for fraud and for someone asking for a copy of a
  customer's bank reference. Do not paste live UTR or cheque images into a chat.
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
- **Problem:** every receipt posted as sales because the money arrived.
  **Solution:** `Receipt Type` and `Treats as Sale Income` are fields, not assumptions. Fill
  them before the entry, not at month end.
- **Problem:** the unapplied balance is quietly dropped so the row balances.
  **Solution:** hold it in `Unapplied Amount` and carry it forward until it is identified.
- **Problem:** the mode is left blank, so cash and bank never reconcile separately.
  **Solution:** `Receipt Mode` is required; a receipt with no mode cannot be reconciled.
- **Problem:** all four artifacts drift apart.
  **Solution:** derive all four from the field list in this file, never by hand.
- **Problem:** Notion import shows every column as Text.
  **Solution:** that is expected. Apply the property mapping table once, after import.

## Related Skills

- @accounting-audit-system-builder - routes to this skill and the other 15 modules.
- @sales-accounting - the invoice side of `Sales Invoice Allocated`.
- @payment-accounting - the other half of the cash and bank movement.
- @source-document-filing - holds the `Source Document` target.
- @party-ledger-reconciliation - proves the debtor balance after allocation.
- @day-book - the daily book these receipts land in.
- @tds-booking-payment - carries `Withholding or Collection Tax (Confirmed Treatment)` through to the return.
- @petty-cash-management - the same receipt-versus-income question in cash.
- @monthly-closing-statements - where the unapplied balance either clears or gets written off.
- @credit-cycle-analysis - uses the unallocated balance to age the debtors.
- @audit-preparation - the receipt register is an audit-trail item.
- @expense-accounting - the receipt side that is not income at all.

## Reusable Prompt

```
I want to set up receipt accounting - every rupee received, its mode, its type, its
allocation against an invoice and its reconciliation to cash or bank - for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema and a Notion property mapping. Data only.
```

## Recognition and artifact limits

Receipt labels do not determine revenue recognition; an invoice settlement can clear a receivable without recognizing revenue again. Define whether gross received is actual bank cash, invoice settlement including payer withholding, or an amount including seller-collected tax. The simple allocated-plus-unapplied equation applies only within one explicitly defined basis and currency; fees, withholding, refunds and FX need separate components or an approved adjustment model. Use an allocation child table for one receipt covering multiple invoices. Synthetic names, references and values are not transaction evidence. SQL timestamp defaults do not update automatically and string relations are not foreign keys; add explicit validation for amounts, balancing and Done status. JSON date formats require a supporting validator. No generator is bundled, so verify cross-format mappings manually, and protect spreadsheet exports against formula-leading free text for the chosen importer.
