# Conteúdo modularizado

| VAT Amount | Number (format: currency) | Convert to Number, set format to Currency |
| TDS Rate % | Number | Convert to Number |
| TDS Amount | Number (format: currency) | Convert to Number, set format to Currency |
| Net Payable | Number (format: currency) | Convert to Number, set format to Currency |
| Classification | Select (add options after import) | Convert to Select, add options: "Inventory/Purchase", "Expense", "Fixed Asset", "Other" |
| Ledger Account | Text | Leave as Text |
| Source Document | Relation (link to the target database) | Convert to Relation, link to the target database |
| Payment Status | Select (add options after import) | Convert to Select, add options: "Unpaid", "Part Paid", "Paid", "Overdue" |
| Amount Paid | Number (format: currency) | Convert to Number, set format to Currency |
| Balance | Number (format: currency) | Convert to Number, set format to Currency |
| VAT Register Updated | Select (add options after import) | Convert to Select, add options: "Not started", "In progress", "Blocked", "Done", "Cancelled" |
| Entry Verified | Select (add options after import) | Convert to Select, add options: "Not started", "In progress", "Blocked", "Done", "Cancelled" |
| Prepared By | Text | Leave as Text |
| Verified By | Text | Leave as Text |
| Notes | Text | Leave as Text |
| Purchase ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`,
and anything pointing at another table stays `relation`.

## Record grain and calculation contract

The synthetic row assumes one invoice with one uniform item/tax basis: 500 × 169 = 84,500; illustrative VAT = 15,210 and withholding = 2,112.50 both use that gross base; payable = 84,500 + 15,210 - 2,112.50 = 97,597.50, and balance = 97,597.50 - 50,000 = 47,597.50. These rates, bases and labels do not establish tax applicability. Confirm jurisdiction, currency, recoverability, rounding and legal sections with the owner/professional before a real design. Split invoice lines and header/payment allocations when rates, classification, POs or receipts differ; do not duplicate invoice totals per line.

Unknown numeric amounts use SQL NULL / JSON null / empty CSV cells and a documented missing-data state; never insert the word Unknown into numeric cells or substitute zero. The generic NUMERIC/number Field Reference denotes non-null values; nullability is defined above. A required key may have a null value while review stays incomplete. Keep source IDs stable strings in all formats, and ensure Purchase Number is the Notion Title. Define source/period and cross-field validation before treating Paid, VAT updated or Entry verified as complete; review status does not evidence legal filing or actual payment. updated_at needs an application/trigger update, not just a default.

Spreadsheet-safe export must handle formula-leading text without corrupting original identifiers; preserve raw source separately and document the export transformation.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Purchase Number | `text` | `VARCHAR(255)` | `string` | Title | `PUR-2026-0041` |
| 2 | Supplier | `text` | `VARCHAR(255)` | `string` | Text | `Bluepeak Supplies` |
| 3 | Supplier PAN/VAT | `text` | `VARCHAR(255)` | `string` | Text | `SYNTHETIC-TAX-ID` |
| 4 | Purchase Order | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `PO-2026-0187` |
| 5 | Delivery Challan | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `DC-2026-0902` |
| 6 | Supplier Invoice Number | `text` | `VARCHAR(255)` | `string` | Text | `INV-8841` |
| 7 | Invoice Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-14` |
| 8 | Item/Expense Description | `text` | `VARCHAR(255)` | `string` | Text | `Corrugated cartons 3 ply` |
| 9 | Quantity | `number` | `NUMERIC` | `number` | Number | `500` |
| 10 | UOM | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Nos` |
| 11 | Rate | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `169.00` |
| 12 | Gross Amount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `84500.00` |
| 13 | VAT Rate % | `number` | `NUMERIC` | `number` | Number | `18` |
| 14 | VAT Amount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `15210.00` |
| 15 | TDS Rate % | `number` | `NUMERIC` | `number` | Number | `2.5` |
| 16 | TDS Amount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `2112.50` |
| 17 | Net Payable | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `97597.50` |
| 18 | Classification | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Inventory/Purchase` |
| 19 | Ledger Account | `text` | `VARCHAR(255)` | `string` | Text | `Purchases - Cartons` |
| 20 | Source Document | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `DOC-2026-0442` |
| 21 | Payment Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Part Paid` |
| 22 | Amount Paid | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `50000.00` |
| 23 | Balance | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `47597.50` |
| 24 | VAT Register Updated | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Done` |
| 25 | Entry Verified | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `In progress` |
| 26 | Prepared By | `text` | `VARCHAR(255)` | `string` | Text | `Ananya Rao` |
| 27 | Verified By | `text` | `VARCHAR(255)` | `string` | Text | `Vikram Singh` |
| 28 | Notes | `long_text` | `TEXT` | `string` | Text | `Rate compared against PO-2026-0187; quantity matched with DC-2026-0902.` |
| 29 | Purchase ID | `id` | `VARCHAR(255) PRIMARY KEY` | `string` | Text (preserve source ID) | `PUR-ID-0041` |

## Select Options

**UOM**

```
Nos | Kg | Litre | Metre | Set | Hour | Box | Packet
```
**Classification**

```
Inventory/Purchase | Expense | Fixed Asset | Other
```
**Payment Status**

```
Unpaid | Part Paid | Paid | Overdue
```
**VAT Register Updated**

```
Not started | In progress | Blocked | Done | Cancelled
```
**Entry Verified**

```
Not started | In progress | Blocked | Done | Cancelled
```

## Relations

Link fields: `Purchase Order`, `Delivery Challan`, `Source Document`

- `Purchase Order` -> the purchase order the invoice was booked against.
- `Delivery Challan` -> the delivery challan that evidences receipt of goods.
- `Source Document` -> the filed document register row for the invoice and its support.

## Examples

**Prompt**

```
Supplier bills pile up for a week before anyone checks the VAT on them.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many supplier bills a month?
> **A:** Around forty.
>
> **Q:** Do you always have the PO and challan?
> **A:** Usually, not always.
>
> **Q:** Is TDS deducted on any of them?
> **A:** Yes, on a few.

**Recommended next step** - offered, not built:

> One purchase record per verified invoice, carrying the PO, challan and source document as relations, the VAT and TDS figures, the classification, and a review status - five steps: verify, file, update the Purchase VAT Register, record in software, review against the originals.
>
> Workflow: Invoice verified → Documents filed → VAT register updated → Booked and classified → Reviewed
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
- Does not post to the accounting package, pay suppliers, or file the VAT return.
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

- @accounting-audit-system-builder - routes to this skill and the other accounting modules.
- @source-document-filing - files the invoice with its PO, challan and other support.
- @tds-booking-payment - books and pays the withholding deducted here.
- @payment-accounting - clears the payable carried in Net Payable and Balance.
- @expense-accounting - the same flow for bills booked as expense rather than stock.
- @inventory-stock-reconciliation - checks the stock side of Inventory/Purchase entries.
- @party-ledger-reconciliation - reconciles the supplier balance against this register.

## Reusable Prompt

```
I want to set up verified purchase invoices, booked and traceable to their PO and challan for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema and a Notion property mapping. Data only.
```
