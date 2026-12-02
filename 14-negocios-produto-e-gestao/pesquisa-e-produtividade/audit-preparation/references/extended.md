# Conteúdo modularizado

| 1 | Audit Item | `text` | `VARCHAR(255)` | `string` | Text | `Bank reconciliation statement` |
| 2 | Section | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Banking & Financing` |
| 3 | Document Required | `text` | `VARCHAR(255)` | `string` | Text | `Bank reconciliation statements for all accounts, for the period` |
| 4 | Reference/Location | `text` | `VARCHAR(255)` | `string` | Text | `Audit File 2026 / Section E` |
| 5 | Period Covered | `text` | `VARCHAR(255)` | `string` | Text | `FY 2025-26` |
| 6 | Requested Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-05` |
| 7 | Received Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-09` |
| 8 | Days Pending | `number` | `NUMERIC` | `number` | Number | `4` |
| 9 | Prepared By | `text` | `VARCHAR(255)` | `string` | Text | `Example Preparer` |
| 10 | Reviewed By | `text` | `VARCHAR(255)` | `string` | Text | `Example Reviewer` |
| 11 | Query Raised | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `No` |
| 12 | Query Detail | `long_text` | `TEXT` | `string` | Text | `None raised` |
| 13 | Auditor Note | `long_text` | `TEXT` | `string` | Text | `No query this cycle` |
| 14 | Adjustment Required | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `No` |
| 15 | Adjustment Reference | `text` | `VARCHAR(255)` | `string` | Text | `Not applicable` |
| 16 | Adjusted | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Not Required` |
| 17 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Done` |
| 18 | Notes | `long_text` | `TEXT` | `string` | Text | `Filed with the reconciliation pack; no query raised.` |
| 19 | Audit File ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

## Select Options

**Section**

```
Financial Information | Permanent Company Documents | Revenue & Receivable Documents | Purchase & Payable Documents | Banking & Financing | Payroll | Fixed Assets | Tax & Statutory Documents | Other Supporting Documents | Audit Working Papers
```
**Query Raised**

```
Yes | No
```
**Adjustment Required**

```
Yes | No
```
**Adjusted**

```
Yes | No | Not Required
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
The auditor asked for twelve documents in one email and we found seven of them.
```

**Context first** - one question per message, nothing already answered:

> **Q:** What sort of audit is it?
> **A:** Statutory, by a firm in the city. Our first one, actually - we registered in March.
>
> **Q:** What exists today?
> **A:** Bank statements and invoices. The registration papers are in a folder somewhere.
>
> **Q:** Who tracks requests when they come in?
> **A:** Nobody. They come to me and I forward them on to the accountant.

**Recommended next step** - offered, not built:

> One audit file record per document, tagged to the section of the file it belongs to, carrying the request date, the received date, days pending and any query or adjustment, so the file is assembled continuously instead of hunted for in the last week of the year.
>
> Workflow: Section listed → Document identified → Request logged → Document prepared → Handover and receipt → Query or adjustment tracked → File closed
>
> Want the CSV, SQL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Keep display names identical across CSV and JSON; document normalized SQL identifiers.
- Use `relation` for anything that points at another table, `text` only for free text.
- Money fields are `currency`, never `text`. Dates are `date`, never free text.
- If the user requests an example row, keep it obviously fake so nobody imports it as real data.
- Build the file across the year, not in the last week. Every record created after the
  request date was already late.
- Hold current originals for permanent documents and tax filings - a registration
  certificate, a licence, a filed return with its acknowledgement. Record whether the auditor accepts the available copy/digital acknowledgement; "we could probably get it" is not evidence of receipt.
- Record the query and the answer on the same row as the document. A query answered
  somewhere else is a query that gets raised again next year.
- Use `Not Required` on `Adjusted` where no adjustment was needed, and leave it blank
  nowhere - the difference between "no adjustment needed" and "not looked at" matters.

## Limitations

- Empty template only. It does not perform the audit, test balances, sample transactions,
  verify existence or assess internal control.
- It does not give assurance on the financial statements and expresses no opinion on
  them. Only a qualified auditor, appointed and working independently, can do that. This
  record says a document was received; it says nothing about whether the document supports
  the numbers.
- The ten sections are a checklist of what is usually asked for, not a guarantee. An
  auditor may ask for more, and a first audit usually does.
- It does not chase the auditor, negotiate scope or manage the engagement.
- A row marked `Done` means the document was handed over. It does not mean the document
  was correct, current or accepted.
- It does not verify originals against an issuing authority. Someone has to check that
  the registration is live and the filing was actually made.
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
- An audit file is the most sensitive document set a business holds: bank statements,
  salary registers, registration papers, tax filings. Keep the file access-limited to
  those who need it, keep originals in a secure place, and do not paste live account
  numbers, PAN numbers or employee details into a shared chat.
- Never enter an auditor's personal details, signature or registration as example data.
  Use placeholders.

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
- **Problem:** file assembled the week the auditor arrives, half of it missing.
  **Solution:** build the section list at the start of the year and open a record per
  document then, not when the request lands.
- **Problem:** a permanent document filed as a photocopy of a photocopy of a scan.
  **Solution:** get the current original, check the registration or licence is live, and
  record where the original is held.
- **Problem:** a query was answered but the record still reads `No`.
  **Solution:** close the loop on the same row - query, answer, and the adjustment
  reference if one followed.

## Related Skills

- @accounting-audit-system-builder - routes to this skill and the other accounting modules.
- @source-document-filing - where the documents collected here are stored day to day.
- @party-ledger-reconciliation - the reconciliations that form the working papers.
- @inventory-stock-reconciliation - the stock working papers the auditor will ask for.
- @monthly-closing-statements - the statements and the trial balance in section A.
- @day-book - the cash book and day book in section A.
- @salary-wage-accounting - the payroll records behind section F.
- @tds-booking-payment - the withholding returns and vouchers behind section H.
- @expense-accounting - the expense detail supporting the profit and loss account.
- @receipt-accounting - the receipt trail behind the cash book.
- @payment-accounting - the payment trail behind the cash book.
- @credit-cycle-analysis - the receivables and payables analysis the auditor reads.

## Reusable Prompt

```
I want to set up the audit file checklist, so nothing the auditor asks for has to be hunted for at year end, for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema and a Notion property mapping. Data only.
```

For this register, define `Days Pending` as the nonnegative calendar-day difference from Requested Date to Received Date, or the explicit report-as-of date when outstanding. Do not treat missing dates as zero or permit receipt before request. Select values and Done/adjustment/query consistency require application validation; the shown SQL and JSON schemas do not enforce those business rules, and JSON date formats require a validator configured for format assertions. `updated_at DEFAULT NOW()` initializes the value only; updates need explicit application/trigger logic. This remains an empty-template/document tracking workflow, not an audit opinion or proof a document is legally sufficient.
