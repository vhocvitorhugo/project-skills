# Conteúdo modularizado

| Payments | Relation (link to the target database) | Convert to Relation, link to the target database |
| Amount Paid | Number (format: currency) | Convert to Number, set format to Currency |
| Balance | Number (format: currency) | Convert to Number, set format to Currency |
| Days Overdue | Number | Convert to Number |
| Aging | Text | Leave as Text |
| Payment Status | Select (add options after import) | Convert to Select, add options: "Draft", "Sent", "Part Paid", "Paid", "Overdue", "Cancelled" |
| Status | Select (add options after import) | Convert to Select, add options: "Draft", "Issued", "Sent", "Part Paid", "Paid", "Void" |
| Sent Date | Date | Convert to Date |
| Prepared By | Text | Leave as Text |
| Approved By | Text | Leave as Text |
| Notes | Text | Leave as Text |
| Invoice ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`,
and anything pointing at another table stays `relation`.

For the synthetic row, taxable base = subtotal − discount = 113280.00; illustrative tax = 20390.40; gross total = 133670.40; net collectible after withholding = 113670.40; balance = net collectible − amount paid = 13670.40. This assumes withholding is separately credited and not included again in cash payments; local tax/discount rules must be verified. Aging requires an explicit as-of date (2026-09-26 for this example), timezone and treatment of draft/void invoices. A template does not calculate or enforce these relationships.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Invoice Number | `text` | `VARCHAR(255)` | `string` | Text | `INV-1041` |
| 2 | Client | `text` | `VARCHAR(255)` | `string` | Text | `Northwind Traders` |
| 3 | Project | `text` | `VARCHAR(255)` | `string` | Text | `Website Redesign` |
| 4 | Issue Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-15` |
| 5 | Payment Terms (Days) | `number` | `NUMERIC` | `number` | Number | `30` |
| 6 | Due Date | `date` | `DATE` | `string, format: date` | Date | `2026-09-14` |
| 7 | Currency | `text` | `VARCHAR(255)` | `string` | Text | `INR` |
| 8 | Time Entries | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `TIME-2026-011, TIME-2026-012` |
| 9 | Subtotal | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `118000.00` |
| 10 | Discount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `4720.00` |
| 11 | Tax Rate % | `number` | `NUMERIC` | `number` | Number | `18` |
| 12 | Tax Amount | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `20390.40` |
| 13 | Withholding Tax | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `20000.00` |
| 14 | Total | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `133670.40` |
| 15 | Payments | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `PAY-2210` |
| 16 | Amount Paid | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `100000.00` |
| 17 | Balance | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `13670.40` |
| 18 | Days Overdue | `number` | `NUMERIC` | `number` | Number | `12` |
| 19 | Aging | `text` | `VARCHAR(255)` | `string` | Text | `0-30 days` |
| 20 | Payment Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Part Paid` |
| 21 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Issued` |
| 22 | Sent Date | `date` | `DATE` | `string, format: date` | Date | `2026-08-15` |
| 23 | Prepared By | `text` | `VARCHAR(255)` | `string` | Text | `Ananya Rao` |
| 24 | Approved By | `text` | `VARCHAR(255)` | `string` | Text | `Vikram Singh` |
| 25 | Notes | `long_text` | `TEXT` | `string` | Text | `Follow-up sent in September; the client queried the retainer line, not the hours.` |
| 26 | Invoice ID | `id` | `VARCHAR(255) PRIMARY KEY` | `string` | Text (preserve source ID) | `INVREC-1041` |

## Select Options

**Payment Status**

```
Draft | Sent | Part Paid | Paid | Overdue | Cancelled
```
**Status**

```
Draft | Issued | Sent | Part Paid | Paid | Void
```

## Relations

Link fields: `Time Entries`, `Payments`

## Examples

**Prompt**

```
We invoice from three places and cannot tell what is overdue.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many clients?
> **A:** Fifteen.
>
> **Q:** Billing type?
> **A:** Monthly retainer, mostly.
>
> **Q:** Payment terms?
> **A:** Net 30.

**Recommended next step** - offered, not built:

> One invoice record with the client, the amount, the due date and the status, and let the accounting package handle the actual invoice document.
>
> Workflow: Work recorded → Invoice raised → Status tracked → Chased → Paid or overdue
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
- Does not raise, send or collect any money.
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

- [Module catalog](https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md) - find the relevant module, then read its skill.
- @people-directory - the employee master record most modules link to.
- @notification-reminder-hub - turns due dates in this module into reminders.

## Reusable Prompt

```
I want to set up invoices from billable time or fixed fees, with tax, due dates and aging for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

