# Conteúdo modularizado

The month-end review filters on `expense_date` and the review queue filters on
`entry_verified`; add an index on each column in the target database once the engine and
its index syntax are known.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Expense Accounting",
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "Expense Number": { "type": "string" },
    "Expense Date": { "type": "string", "format": "date" },
    "Category": { "type": "string" },
    "Payee": { "type": "string" },
    "Payee PAN": { "type": "string" },
    "Payee VAT Number": { "type": "string" },
    "Bill/Invoice Number": { "type": "string" },
    "Bill Date": { "type": "string", "format": "date" },
    "Document Type": { "type": "string" },
    "Internal Support Justified": { "type": "string" },
    "Justification": { "type": "string" },
    "Amount": { "type": "number" },
    "VAT Status": { "type": "string" },
    "VAT Rate %": { "type": "number" },
    "VAT Amount": { "type": "number" },
    "Ledger Account": { "type": "string" },
    "Approved By": { "type": "string" },
    "Source Document": { "type": "string" },
    "Entry Verified": { "type": "string" },
    "Prepared By": { "type": "string" },
    "Notes": { "type": "string" },
    "Expense ID": { "type": "integer" }
  },
  "required": ["Expense Date", "Document Type", "Amount", "Entry Verified"]
}
```

`required` is justified field by field. `Expense Date` is needed or the row is not an
expense record. `Document Type` is needed or the evidence behind the row is unstated.
`Amount` is needed or there is no expense. `Entry Verified` is the state of the record, so
it must always be explicit. `VAT Rate %` and `VAT Amount` are optional because a user may
not know the rate or the treatment; they become required only after a rate and a treatment
are confirmed - never before. `VAT Status`, `Internal Support Justified`, `Counted`-
equivalent flags and any calculated value stay optional while their source may be missing.

```markdown
| CSV column | Notion property | Set after import |
|---|---|---|
| Expense Number | Title | Use as the database title |
| Expense Date | Date | Convert to Date |
| Category | Select | Convert to Select, add options after import: "Rent", "Utilities", "Travel", "Professional Fees", "Marketing", "Repairs", "Insurance", "Subscriptions", "Bank Charges", "Office Supplies", "Salaries & Wages", "Other" |
| Payee | Text | Leave as Text |
| Payee PAN | Text | Leave as Text |
| Payee VAT Number | Text | Leave as Text |
| Bill/Invoice Number | Text | Leave as Text |
| Bill Date | Date | Convert to Date |
| Document Type | Select | Convert to Select, add options after import: "Tax Invoice", "Bill", "Receipt", "Internal Supporting Document", "Wage Sheet", "Rent Agreement/Record", "Bank Statement", "Other" |
| Internal Support Justified | Select | Convert to Select, add options after import: "Yes", "No", "Not Applicable" |
| Justification | Text | Leave as Text |
| Amount | Number (format: currency) | Convert to Number, set format to Currency |
| VAT Status | Select | Convert to Select, add options after import: "Registered", "Unregistered", "Exempt", "Unknown" |
| VAT Rate % | Number | Convert to Number |
| VAT Amount | Number (format: currency) | Convert to Number, set format to Currency |
| Ledger Account | Text | Leave as Text |
| Approved By | Text | Leave as Text |
| Source Document | Relation | Convert to Relation only after `source-document-filing` is imported as its own database, or keep it as Text until then |
| Entry Verified | Select | Convert to Select, add options after import: "Not started", "In progress", "Blocked", "Done", "Cancelled" |
| Prepared By | Text | Leave as Text |
| Notes | Text | Leave as Text |
| Expense ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
```

**Out of scope for an expense-only build.** These appear only if the user asked for payment
or withholding tracking, and the basis must be defined before they are added:

```text
Payment Mode | Payment Date | Payment Reference | Net Payable | TDS Rate % | TDS Amount | Department
```

`Net Payable` is never added on the assumption that it equals `Amount + VAT - TDS`. Define
the basis first, or leave it out. Where TDS/withholding is not used at all, the TDS fields
are absent from the minimum schema - not present and optional - and no TDS workflow is
created.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Expense Number | `text` | `VARCHAR(255)` | `string` | Title | `EXP-EXAMPLE-001` |
| 2 | Expense Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 3 | Category | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Professional Fees` |
| 4 | Payee | `text` | `VARCHAR(255)` | `string` | Text | `Example Supplier` |
| 5 | Payee PAN | `text` | `VARCHAR(255)` | `string` | Text | `PAN-EXAMPLE-001` |
| 6 | Payee VAT Number | `text` | `VARCHAR(255)` | `string` | Text | `VAT-EXAMPLE-001` |
| 7 | Bill/Invoice Number | `text` | `VARCHAR(255)` | `string` | Text | `INV-EXAMPLE-001` |
| 8 | Bill Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-10` |
| 9 | Document Type | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Tax Invoice` |
| 10 | Internal Support Justified | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Not Applicable` |
| 11 | Justification | `long_text` | `TEXT` | `string` | Text | `Illustrative row only - a tax invoice is available so no internal support is relied on.` |
| 12 | Amount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `1000.00` |
| 13 | VAT Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Registered` |
| 14 | VAT Rate % | `number` | `NUMERIC` | `number` | Number | `18` |
| 15 | VAT Amount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `152.54` |
| 16 | Ledger Account | `text` | `VARCHAR(255)` | `string` | Text | `Professional Fees` |
| 17 | Approved By | `text` | `VARCHAR(255)` | `string` | Text | `Example Approver` |
| 18 | Source Document | `relation` | `VARCHAR(255)` | `string` | Relation (only once the target database exists) | `DOC-EXAMPLE-001` |
| 19 | Entry Verified | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Done` |
| 20 | Prepared By | `text` | `VARCHAR(255)` | `string` | Text | `Example Preparer` |
| 21 | Notes | `long_text` | `TEXT` | `string` | Text | `Illustrative row only - the VAT figures appear only because the example user supplied a rate and a tax-inclusive basis and no payment is recorded in an expense-only setup.` |
| 22 | Expense ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

Percentage convention for this module: `18` means 18%, never `0.18`. Money is numeric with
no currency symbol in the cell. Dates are ISO `YYYY-MM-DD` in real date fields. Round once,
at the end, and say so.

`Entry Verified` carries the module's status set, so a record must not be `Done` while a
required check is outstanding - an unsupported document, an unset money basis, or an
unconfirmed tax treatment all hold it at `In progress`.

## Select Options

**Category**

```
Rent | Utilities | Travel | Professional Fees | Marketing | Repairs | Insurance | Subscriptions | Bank Charges | Office Supplies | Salaries & Wages | Other
```

**Document Type**

```
Tax Invoice | Bill | Receipt | Internal Supporting Document | Wage Sheet | Rent Agreement/Record | Bank Statement | Other
```

**Internal Support Justified**

```
Yes | No | Not Applicable
```

**VAT Status**

```
Registered | Unregistered | Exempt | Unknown
```

**Entry Verified**

```
Not started | In progress | Blocked | Done | Cancelled
```

Every list above is a starting set, not a confirmed business taxonomy. Do not impose
`Category` on a business that has not confirmed its categories - keep the field configurable
until it does. `Document Type` values are document names, not legal conclusions: a label
here does not make a document legally sufficient, and the tax authority's position is what
settles that. `VAT Status` records what the user said about registration, which is not the
rate and not the treatment. Notion columns say *add options after import* for exactly this
reason. If the user supplied their own values, the user's values win.

## Relations

Link fields: `Source Document` -> `source-document-filing`.

In SQL that is `VARCHAR(255)` with a comment naming the intended target. In Notion it is
declared as `Relation` but resolves only once `source-document-filing` is imported as its
own database; until then keep the imported column as `Text`. No `FOREIGN KEY` is declared,
because the target table is not part of this artifact set.

## Examples

**Prompt**

```
We keep expenses in a notebook and at year end nobody can say which bill is missing.
```

**Context first** - one question per message, nothing already answered:

> **Q:** What do you want to record: expense entries only, payments too, or both?
> **A:** Entries only for now.
>
> **Q:** Do you normally get a bill for every expense?
> **A:** Not for the farm suppliers and not for the rent.
>
> **Q:** What do you keep when there is no formal bill?
> **A:** A payment voucher.
>
> **Q:** Is VAT charged on anything you record here?
> **A:** Yes.
>
> **Q:** Do you know the rate?
> **A:** No.

Recorded: `VAT Rate %` stays `Unknown`. It is not filled with a default, and `VAT Amount`
is not computed from a guessed rate. `Payment Mode`, `Payment Date`, `Payment Reference`,
`Net Payable`, `TDS Rate %`, `TDS Amount` and `Department` are absent, because the user
asked for entries only.

**Recommended next step** - offered, not built:

> One expense row per bill or valid supporting document, carrying the nature of the expense, the document type, the account and the tax information on the same row.
>
> Workflow: Nature identified → Supporting document recorded → Payee verified → Tax treatment recorded → Ledger account assigned → Reviewed → Entry verified
>
> Want the CSV, SQL, JSON Schema and Notion mapping?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Keep every field name identical, and in the same order, across all four artifacts.
- Use `relation` for anything that points at another record, `text` for free text.
- Money is `currency`, never `text`. Dates are `date`, never free text.
- State the money basis in words before you build. An unstated basis is an assumed basis.
- Record the real document type every time. A payment voucher standing in for a bill is
  not automatically adequate; obtain a documented reviewer decision under the applicable rules.
- Set `Internal Support Justified` to `No` and write the reason in `Justification` when you
  cannot explain why internal evidence is acceptable for that expense.
- Keep `Payee PAN` and `Payee VAT Number` as separate fields. Do not merge them into one
  `Payee PAN/VAT` column to save a column - two identifiers in one cell cannot be validated.
- `Approved By` and `Prepared By` are two people doing two jobs. Never fill one from the
  other. If the business also separates verification from approval, add `Verified By` as a
  deliberate field rather than borrowing a name from a neighbouring column.
- If the user requests an example row, keep it obviously fake so nobody imports it as real data.

## Limitations

- Empty template only. It does not compute tax, post entries, or approve anything.
- It does not decide whether a Kharche/Kharpai is acceptable in your case. The acceptability of internal support depends on applicable rules and evidence reviewed by a qualified person. No document type here is declared legally
  sufficient.
- It does not determine tax liability, deductibility, or which rate applies.
- It does not file returns, pay taxes, or give tax, legal or audit advice.
- It does not create the target database for `Source Document`, so the Notion link does not
  resolve until that database is imported.
- Notion relations need the target database imported before the link column resolves.
- Select options are a starting set. Rename them to match how the business talks.
- No automation, reminders or sync. Those need the integration layer.
- Legal, tax and audit review is still required before this drives real decisions.

## Security & Safety Notes

- Never fill in real names, payee details, PAN or VAT numbers, or banking data.
  Placeholders only: `PAN-EXAMPLE-001`, `VAT-EXAMPLE-001`, `INV-EXAMPLE-001`.
- Never populate a real identifier from memory or pattern. A realistic-looking PAN or
  GSTIN is a real-identifier risk, not a formatting nicety.
- Label example rows as synthetic, and keep any tax identifier masked.
- Local reads, generation commands, and validation are part of a requested artifact build.
  External writes, messages, provisioning, and publication require authorization for that
  action and target; existing explicit authorization does not need to be repeated.
- If the user pastes real employee or supplier data, avoid repeating it, use synthetic placeholders, and explain available conversation-retention controls without promising deletion from backups or logs.
- Expense approvals and any tax treatment decision need a qualified human reviewer before
  anything is acted on.


See the [Common Pitfalls](references/common-pitfalls.md) reference for the full guidance.

