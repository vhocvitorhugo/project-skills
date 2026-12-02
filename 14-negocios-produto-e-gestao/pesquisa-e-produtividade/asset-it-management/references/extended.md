# Conteúdo modularizado

}
```

```markdown
| CSV column | Notion property | Set after import |
|---|---|---|
| Asset Name | Title | Use as the database title |
| Asset ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
| Asset Type | Select (add options after import) | Convert to Select, add options: "Laptop", "Monitor", "Phone", "Tablet", "Accessory", "Furniture", "Software License" |
| Assigned Date | Date | Convert to Date |
| Assigned To | Text | Leave as Text |
| Linked Accounts | Relation (link to the target database) | Convert to Relation, link to the target database |
| Brand/Model | Text | Leave as Text |
| Condition | Select (add options after import) | Convert to Select, add options: "New", "Good", "Fair", "Needs Repair", "Retired" |
| Current Value | Number (format: currency) | Convert to Number, set format to Currency |
| Department | Text | Leave as Text |
| Location | Text | Leave as Text |
| Notes | Text | Leave as Text |
| Purchase Date | Date | Convert to Date |
| Purchase Value | Number (format: currency) | Convert to Number, set format to Currency |
| Currency | Text | Leave as Text |
| Return Date | Date | Convert to Date |
| Serial Number | Text | Leave as Text |
| Status | Select (add options after import) | Convert to Select, add options: "In Use", "In Stock", "In Repair", "Retired", "Lost" |
| Warranty Expiry | Date | Convert to Date |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`,
and anything pointing at another table stays `relation`.

Unassigned stock may omit Assigned Date/Assigned To; unknown or nonexistent warranty may omit Warranty Expiry. A return date remains blank while the example is In Use. Warranty duration does not determine accounting depreciation or Current Value: record valuation method/date and have finance review it. Track each assignment/return in a separate history if auditability across holders matters; a single current-holder row loses that history. Linked Accounts stores account-record IDs/relations only, never passwords or tokens.

## Field Reference

`Return Date` may be absent before the relevant lifecycle stage or when no verified source exists. Do not invent values to satisfy a schema.

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Asset Name | `text` | `VARCHAR(255)` | `string` | Text | `Example Laptop 14` |
| 2 | Asset ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |
| 3 | Asset Type | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Laptop` |
| 4 | Assigned Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 5 | Assigned To | `text` | `VARCHAR(255)` | `string` | Text | `Example Employee` |
| 6 | Linked Accounts | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `Workspace, VPN` |
| 7 | Brand/Model | `text` | `VARCHAR(255)` | `string` | Text | `Example Laptop 14 (2023)` |
| 8 | Condition | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `New` |
| 9 | Current Value | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `800.00` |
| 10 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 11 | Location | `text` | `VARCHAR(255)` | `string` | Text | `Example City` |
| 12 | Notes | `long_text` | `TEXT` | `string` | Text | `Warranty expiry is recorded separately from finance valuation and depreciation policy.` |
| 13 | Purchase Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 14 | Purchase Value | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `1000.00` |
| 15 | Currency | `text` | `VARCHAR(255)` | `string` | Text | `INR` |
| 16 | Return Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 17 | Serial Number | `text` | `VARCHAR(255)` | `string` | Text | `SN-EXAMPLE-001` |
| 18 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `In Use` |
| 19 | Warranty Expiry | `date` | `DATE` | `string, format: date` | Date | `2027-11-14` |

## Select Options

**Asset Type**

```
Laptop | Monitor | Phone | Tablet | Accessory | Furniture | Software License
```
**Condition**

```
New | Good | Fair | Needs Repair | Retired
```
**Status**

```
In Use | In Stock | In Repair | Retired | Lost
```

## Relations

Link fields: `Linked Accounts`

## Examples

**Prompt**

```
Laptops keep disappearing after people leave and we cannot find them.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Do you track serial numbers?
> **A:** No.
>
> **Q:** Who assigns?
> **A:** IT, on day one.
>
> **Q:** How many assets?
> **A:** About 40.

**Recommended next step** - offered, not built:

> Track assets as rows with a serial number and a named holder. Assign on day one, release on exit, and the list stays true.
>
> Workflow: Purchase → Assign to person → Store location → Return on exit → Write-off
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
- Does not image devices, wipe them or enforce MDM policy.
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

- [Module Catalog](https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md) - find the relevant module, then read its skill.
- @people-directory - the employee master record most modules link to.
- @notification-reminder-hub - turns due dates in this module into reminders.

## Reusable Prompt

```
I want to set up equipment tracking for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

