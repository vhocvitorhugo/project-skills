# Conteúdo modularizado

      "type": "string"
    },
    "Phone": {
      "type": "string"
    },
    "Probation Status": {
      "type": "string"
    },
    "Profile Photo URL": {
      "type": "string",
      "format": "uri"
    },
    "Skills": {
      "type": "string"
    },
    "Start Date": {
      "type": "string",
      "format": "date"
    },
    "Status": {
      "type": "string"
    },
    "Time Zone": {
      "type": "string"
    },
    "Work Location": {
      "type": "string"
    }
  },
  "required": [
    "Employee ID",
    "Employment Type",
    "Grade Level",
    "Probation Status",
    "Start Date",
    "Status"
  ]
}
```

```markdown
| CSV column | Notion property | Set after import |
|---|---|---|
| Full Name | Title | Use as the database title |
| Annual CTC | Number (format: currency) | Convert to Number, set format to Currency |
| Currency | Text | Leave as Text |
| Date of Birth | Date | Convert to Date |
| Department | Text | Leave as Text |
| Email | Email | Convert to Email |
| Accounts | Text | Leave as Text |
| Emergency Contact | Text | Leave as Text |
| Emergency Phone | Text | Leave as Text |
| Employee ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
| Employment Type | Select (add options after import) | Convert to Select, add options: "Full Time", "Part Time", "Contract", "Intern", "Consultant" |
| End Date | Date | Convert to Date |
| Grade Level | Select (add options after import) | Convert to Select, add options: "L1", "L2", "L3", "L4", "L5", "M1", "M2" |
| KPIs | Text | Leave as Text |
| Job Title | Text | Leave as Text |
| Access Role | Text | Leave as Text |
| LinkedIn | URL | Convert to URL |
| Manager | Text | Leave as Text |
| Nationality | Text | Leave as Text |
| Notes | Text | Leave as Text |
| Phone | Text | Leave as Text |
| Probation Status | Select (add options after import) | Convert to Select, add options: "Not Started", "In Progress", "Passed", "Failed", "Extended" |
| Profile Photo URL | URL | Convert to URL |
| Skills | Text | Leave as Text |
| Start Date | Date | Convert to Date |
| Status | Select (add options after import) | Convert to Select, add options: "Active", "On Leave", "Notice Period", "Exited" |
| Time Zone | Text | Leave as Text |
| Work Location | Text | Leave as Text |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`,
and anything pointing at another table stays `relation`.

The comprehensive example is an **HR-restricted master template**, not a company-wide directory. Default shared output must omit compensation, birth date, nationality, emergency contacts, private phones and free-text HR notes unless explicitly needed and access-controlled. Hidden Notion properties/views are not a confidentiality boundary; use a separate restricted database/schema with real access controls. Keep only required data with an approved retention/deletion policy. An `Access Role` text field does not provision permissions. Preserve stable source employee IDs across formats; do not renumber on reimport. CSV phone/text values beginning with `=`, `+`, `-` or `@` require safe text import/formula-injection handling without silently changing canonical values.

## Field Reference

`End Date` may be absent before the relevant lifecycle stage or when no verified source exists. Do not invent values to satisfy a schema.

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Full Name | `text` | `VARCHAR(255)` | `string` | Title | `Aarav Sharma` |
| 2 | Annual CTC | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `1200000.00` |
| 3 | Currency | `text` | `VARCHAR(255)` | `string` | Text | `INR` |
| 4 | Date of Birth | `date` | `DATE` | `string, format: date` | Date | `1991-04-18` |
| 5 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 6 | Email | `email` | `VARCHAR(255)` | `string, format: email` | Email | `aarav.sharma@example.com` |
| 7 | Accounts | `text` | `VARCHAR(255)` | `string` | Text | `Payroll portal, HRIS` |
| 8 | Emergency Contact | `text` | `VARCHAR(255)` | `string` | Text | `Anil Sharma` |
| 9 | Emergency Phone | `text` | `VARCHAR(255)` | `string` | Text | `+91 98xxxxxx34` |
| 10 | Employee ID | `id` | `VARCHAR(255) PRIMARY KEY` | `string` | Text (preserve source ID) | `EMP-001` |
| 11 | Employment Type | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Full Time` |
| 12 | End Date | `date` | `DATE` | `string, format: date` | Date | `2027-03-31` |
| 13 | Grade Level | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `L1` |
| 14 | KPIs | `text` | `VARCHAR(255)` | `string` | Text | `On-time delivery %` |
| 15 | Job Title | `text` | `VARCHAR(255)` | `string` | Text | `Delivery Manager` |
| 16 | Access Role | `text` | `VARCHAR(255)` | `string` | Text | `Line manager` |
| 17 | LinkedIn | `url` | `TEXT` | `string, format: uri` | URL | `https://linkedin.com/in/aarav-sharma-example` |
| 18 | Manager | `text` | `VARCHAR(255)` | `string` | Text | `Sneha Iyer` |
| 19 | Nationality | `text` | `VARCHAR(255)` | `string` | Text | `Indian` |
| 20 | Notes | `long_text` | `TEXT` | `string` | Text | `Joined from a competitor; notice period is one month.` |
| 21 | Phone | `text` | `VARCHAR(255)` | `string` | Text | `+91 98xxxxxx21` |
| 22 | Probation Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Passed` |
| 23 | Profile Photo URL | `url` | `TEXT` | `string, format: uri` | URL | `https://example.com/photo.jpg` |
| 24 | Skills | `text` | `VARCHAR(255)` | `string` | Text | `Excel, SQL, Client Handling` |
| 25 | Start Date | `date` | `DATE` | `string, format: date` | Date | `2021-03-08` |
| 26 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Active` |
| 27 | Time Zone | `text` | `VARCHAR(255)` | `string` | Text | `IST (UTC+5:30)` |
| 28 | Work Location | `text` | `VARCHAR(255)` | `string` | Text | `Bengaluru` |

## Select Options

**Employment Type**

```
Full Time | Part Time | Contract | Intern | Consultant
```
**Grade Level**

```
L1 | L2 | L3 | L4 | L5 | M1 | M2
```
**Probation Status**

```
Not Started | In Progress | Passed | Failed | Extended
```
**Status**

```
Active | On Leave | Notice Period | Exited
```

## Relations

Link fields: none

## Examples

**Prompt**

```
Our employee list lives in three spreadsheets and none agree.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Store salary on it?
> **A:** Yes, HR only.
>
> **Q:** Remote?
> **A:** Half the team.
>
> **Q:** Where is it now?
> **A:** Three spreadsheets.

**Recommended next step** - offered, not built:

> One person record per human, with the sensitive fields separated out. Most modules should link to it, not duplicate it.
>
> Workflow: Joiner → Person record → Links to other modules → Change → Exit record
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
- Does not hold payroll, tax or banking data. It references those, it does not own them.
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
I want to set up employee master data for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

