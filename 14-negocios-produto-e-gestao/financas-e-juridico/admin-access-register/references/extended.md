# Conteúdo modularizado

| 4 | Backup Admin | `text` | `VARCHAR(255)` | `string` | Text | `Example Backup Admin` |
| 5 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 6 | Access Level | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Full` |
| 7 | Number of Admin Users | `integer` | `INTEGER` | `integer, minimum: 0` | Number | `3` |
| 8 | Billing Owner | `text` | `VARCHAR(255)` | `string` | Text | `Example Owner` |
| 9 | Plan | `text` | `VARCHAR(255)` | `string` | Text | `Business` |
| 10 | Seats | `integer` | `INTEGER` | `integer, minimum: 0` | Number | `5` |
| 11 | Renewal Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 12 | Company Owned Account | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `TRUE` |
| 13 | Shared Login | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 14 | Password Manager Entry | `text` | `VARCHAR(255)` | `string` | Text | `Shared vault - Finance` |
| 15 | Two Factor On | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `TRUE` |
| 16 | Last Access Review | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 17 | Next Access Review | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 18 | Offboarding Checklist Item | `text` | `VARCHAR(255)` | `string` | Text | `Remove from payroll, revoke accounts, collect laptop` |
| 19 | Risk Level | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Low` |
| 20 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Provisioned` |
| 21 | Notes | `long_text` | `TEXT` | `string` | Text | `Shared logins retired after the February access review; two orphaned accounts still need an owner.` |
| 22 | Admin ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

## Select Options

**Category**

```
General | Operations | Finance | People | Compliance
```
**Access Level**

```
Full | Write | Read | No Access
```
**Risk Level**

```
Low | Medium | High | Critical
```
**Status**

```
Requested | Approved | Provisioned | Review Due | Revoked
```

## Relations

Link fields: none

## Examples

**Prompt**

```
We have admin accounts for people who left two years ago.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Which systems?
> **A:** Accounting, CRM and email.
>
> **Q:** Named owner each?
> **A:** Not always.
>
> **Q:** Shared logins?
> **A:** Yes, one or two.

**Recommended next step** - offered, not built:

> Keep one row per system with named main and backup admins, aggregate admin count and review dates. Shared logins are the first thing to fix.
>
> Workflow: System listed → Admin account → Owner and approver → Periodic review → Removal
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
- Does not grant, change or revoke access on any system.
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
I want to set up who holds admin rights on each system, with a backup admin and review dates for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```


Unknown checkbox states need a separate Unknown/Yes/No select or review field before Notion import: an unchecked checkbox cannot distinguish unknown from confirmed false. Aggregate MFA status does not prove every privileged account is protected; verify account-level evidence, exception owners and review dates. Restrict the register itself because admin identities and vault references are sensitive. Use the included manual mapping if the optional companion skill is unavailable. `updated_at` is not automatic on updates without an application/trigger.
