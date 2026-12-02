# Conteúdo modularizado

| 3 | Document Number | `text` | `VARCHAR(255)` | `string` | Text | `INV-8841` |
| 4 | Document Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-14` |
| 5 | Party Name | `text` | `VARCHAR(255)` | `string` | Text | `Bluepeak Supplies` |
| 6 | Party PAN/VAT | `text` | `VARCHAR(255)` | `string` | Text | `MASKED-TAX-ID` |
| 7 | Amount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `84500.00` |
| 8 | Currency | `text` | `VARCHAR(255)` | `string` | Text | `INR` |
| 9 | Tax Amount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `15210.00` |
| 10 | TDS Amount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `2112.50` |
| 11 | Source Department | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Purchase` |
| 12 | Index Key | `text` | `VARCHAR(255)` | `string` | Text | `2026/08/BLUEPEAK` |
| 13 | Storage Location | `text` | `VARCHAR(255)` | `string` | Text | `Rack B / Folder 7` |
| 14 | Retention Period | `text` | `VARCHAR(255)` | `string` | Text | `8 years` |
| 15 | Linked Voucher | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `VCH-2026-0912` |
| 16 | Linked Transaction | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `PUR-2026-0041` |
| 17 | Document Availability | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Original on file` |
| 18 | Verification Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `In progress` |
| 19 | Verified By | `text` | `VARCHAR(255)` | `string` | Text | `Sneha Iyer` |
| 20 | Verified Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-15` |
| 21 | Notes | `long_text` | `TEXT` | `string` | Text | `Challan and PO filed together with the invoice.` |
| 22 | Document Filing ID | `id` | `VARCHAR(255) PRIMARY KEY` | `string` | Text (preserve source ID) | `FILE-0442` |

## Select Options

**Document Type**

```
Purchase Invoice | Sales Invoice | Purchase Order | Sales Order | Delivery Challan | Receipt | Payment Voucher | Bank Statement | Cheque Record | Expense Bill | Contract/Agreement | Salary Sheet | Wage Sheet | Tax Document | TDS Document | Import Document | Fixed Asset Invoice | Other
```
**Source Department**

```
Sales | Purchase | Accounts | Payroll | Admin | Finance
```
**Document Availability**

```
Original on file | Copy on file | Awaiting from party | Not available | Duplicate
```
**Verification Status**

```
Not started | In progress | Blocked | Done | Cancelled
```

## Relations

Link fields: `Linked Voucher`, `Linked Transaction`

- `Linked Voucher` -> the accounting voucher the document supports.
- `Linked Transaction` -> the purchase, sales or payment record the document supports.

## Examples

**Prompt**

```
Our accountant keeps asking for supporting documents and nobody can find them.
```

**Context first** - one question per message, nothing already answered:

> **Q:** What is filed today?
> **A:** Invoices and challans, mostly paper.
>
> **Q:** How are they sorted?
> **A:** By month, in separate folders.
>
> **Q:** How long do you keep them?
> **A:** Eight years, the accountant said.

**Recommended next step** - offered, not built:

> One register row per document, with a reference key built as `period/party` (for example `2026/08/BLUEPEAK`) so retrieval is by month and by party, and relation links to the voucher and the transaction it supports.
>
> Workflow: Document received → Referenced and indexed → Filed → Linked to entry → Verified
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
- Does not scan, store or digitise documents, and does not set retention policy for the business.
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
- @purchase-accounting - the purchase entries these documents support.
- [sales-accounting](https://github.com/sickn33/agentic-awesome-skills/blob/main/skills/sales-accounting/SKILL.md) - the sales entries these documents support.
- @payment-accounting - the payment entries these documents support.
- @audit-preparation - reads this register to answer evidence requests.

## Reusable Prompt

```
I want to set up an indexed register of every supporting document, linked to the entry it supports for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema and a Notion property mapping. Data only.
```
