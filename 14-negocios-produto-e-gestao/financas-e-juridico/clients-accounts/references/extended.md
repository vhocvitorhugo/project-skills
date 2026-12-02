# Conteúdo modularizado

| Projects | Text | Leave as Text. Denormalised list, not a Notion Relation: the project table is not part of this build |
| Invoices | Text | Leave as Text. Denormalised list, not a Notion Relation: the invoice table is not part of this build |
| Total Invoiced | Number (format: currency) | Convert to Number, set format to Currency |
| Total Paid | Number (format: currency) | Convert to Number, set format to Currency |
| Outstanding | Number (format: currency) | Convert to Number, set format to Currency, and do not type it: it is calculated from Total Invoiced - Total Paid |
| Client Portal Access | Text | Leave as Text |
| Status | Select | Add options: "Prospect", "Active", "Onboarding", "At Risk", "Closed", "Lost" |
| Notes | Text | Leave as Text |
| Client ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Keep monetary/date semantics; the documented Projects/Invoices convenience lists
remain text, not foreign-key relations.

## Calculation and privacy boundaries

The SQL fragment is PostgreSQL-specific; generated Outstanding is read-only and
becomes NULL when either total is unknown. For CSV/JSON emit recalculated values
only when both inputs are known and preserve unknown by omission/blank, never
invent zero. In Notion, replace imported Outstanding with a separately verified
formula/calculation workflow; a Number property itself enforces no arithmetic.
Totals must share one currency, tax basis and accounting period, with credits and
write-offs reconciled separately; never sum currencies or use this convenience
register as an authoritative ledger. `updated_at DEFAULT NOW()` is insert-only,
not an automatic update trigger. Store IDs as text across formats. Portal Access
is an access-status description, never a login/token/password. Restrict contact,
billing/tax details to approved roles and retention; escape formula-like text
including phone prefixes for spreadsheet-safe export. Relationship owner/next-action
are proposed extensions: add them consistently only when the user requests them.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Client Name | `text` | `VARCHAR(255)` | `string` | Title | `Example Customer` |
| 2 | Client Type | `select` | `VARCHAR(100)` | `string` | Select | `Retainer` |
| 3 | Industry | `text` | `VARCHAR(255)` | `string` | Text | `Professional services` |
| 4 | Contact Person | `text` | `VARCHAR(255)` | `string` | Text | `Example Contact` |
| 5 | Email | `email` | `VARCHAR(255)` | `string, format: email` | Email | `contact@example.com` |
| 6 | Phone | `text` | `VARCHAR(255)` | `string` | Text | `+91 98xxxxxx21` |
| 7 | Billing Address | `text` | `VARCHAR(255)` | `string` | Text | `Example Address, Example City 000000` |
| 8 | Tax ID | `text` | `VARCHAR(255)` | `string` | Text | `PAN-EXAMPLE-001` |
| 9 | Currency | `text` | `VARCHAR(255)` | `string` | Text | `INR` |
| 10 | Tax Basis | `select` | `VARCHAR(100)` | `string` | Select | `Not confirmed` |
| 11 | Payment Terms (Days) | `number` | `NUMERIC` | `number` | Number | `30` |
| 12 | Account Manager | `text` | `VARCHAR(255)` | `string` | Text | `Example Account Manager` |
| 13 | Projects | `text` | `VARCHAR(255)` | `string` | Text | `Website Redesign, Data Migration` |
| 14 | Invoices | `text` | `VARCHAR(255)` | `string` | Text | `INV-EXAMPLE-001, INV-EXAMPLE-002` |
| 15 | Total Invoiced | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `100000.00` |
| 16 | Total Paid | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `90000.00` |
| 17 | Outstanding | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `10000.00` |
| 18 | Client Portal Access | `text` | `VARCHAR(255)` | `string` | Text | `Read-only portal, expires 2026-03-31` |
| 19 | Status | `select` | `VARCHAR(100)` | `string` | Select | `Active` |
| 20 | Notes | `long_text` | `TEXT` | `string` | Text | `Account review set for March once the quarterly numbers are signed off.` |
| 21 | Client ID | `id` | `VARCHAR(100) PRIMARY KEY` | `string` | Text (preserve source ID) | CLIENT-EXAMPLE-001 |

## Select Options

**Tax Basis**

```
Not confirmed | Tax-inclusive | Tax-exclusive
```

A starting set, not a tax conclusion. `Not confirmed` is the correct value until the user says which basis their amounts use; do not deduce it. The options are deliberately not a tax rate, because a rate is a fact about the user that this module cannot know.

**Client Type**

```
Retainer | Project | One Off | Enterprise | SME
```
**Status**

```
Prospect | Active | Onboarding | At Risk | Closed | Lost
```

## Relations

Link fields: none

`Projects` and `Invoices` are **not** relations. They hold a denormalised, comma-separated list of records that
live in their own tables, which are not part of this build. They stay `Text`, and no Notion `Relation` is
created, because the target database does not exist here and inventing one is forbidden. A list written on the
client row will drift from the real records, so treat these as a convenience label, not a source of truth; the
invoice and project tables own that data.

**Link fields: none** is not the same as "no linkage exists". It means this table has no column that holds a
foreign key. The two list fields are the linkage, and they are text on purpose.

## Examples

**Prompt**

```
Client details live in three people inboxes.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many active?
> **A:** About fifteen.
>
> **Q:** Where recorded?
> **A:** One shared spreadsheet.
>
> **Q:** Billing details?
> **A:** In an accounting package.

**Recommended next step** - offered, not built:

> One record per client with a named owner and next action, and keep activity notes on that record rather than in a separate log.
>
> Workflow: Client recorded → Owner assigned → Activity logged → Next action → Review
>
> Want the CSV, SQL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Keep display names identical across CSV and JSON; document normalized SQL identifiers.
- Use real foreign keys/relations only where the target exists; preserve documented denormalized convenience lists as text.
- Money fields are `currency`, never `text`. Dates are `date`, never free text.
- If the user requests an example row, keep it obviously fake so nobody imports it as real data.

## Limitations

- Empty template only. It does not compute payroll, tax, leave balances or KPIs.
- Notion relations need both databases imported before the link column resolves.
- Select options are a starting set. Rename them to match how the business talks.
- No automation, reminders or sync. Those need the integration layer.
- Does not contact clients, send invoices or manage the relationship for you.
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
- **Problem:** `Outstanding` stops matching `Total Invoiced - Total Paid`.
  **Solution:** one of the three was typed rather than calculated. Recalculate the difference every time, and when a credit or write-off explains the gap, say so in `Notes` instead of adjusting a total to force agreement.
- **Problem:** Notion import shows every column as Text.
  **Solution:** that is expected. Apply the property mapping table once, after import.

## Related Skills

- [Module Catalog](https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md) - find the relevant module, then read its skill.
- @people-directory - the employee master record most modules link to.
- @notification-reminder-hub - turns due dates in this module into reminders.

## Reusable Prompt

```
I want to set up every client with contacts, terms and what they owe for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

