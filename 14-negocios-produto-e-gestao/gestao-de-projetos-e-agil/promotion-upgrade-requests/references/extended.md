# Conteúdo modularizado


The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`,
and anything pointing at another table stays `relation`.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Request Title | `text` | `VARCHAR(255)` | `string` | Text | `Promotion to L3` |
| 2 | Employee Name | `text` | `VARCHAR(255)` | `string` | Text | `Example Employee` |
| 3 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 4 | Request Type | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Promotion` |
| 5 | Current Job Title | `text` | `VARCHAR(255)` | `string` | Text | `HR Executive` |
| 6 | Current Grade | `text` | `VARCHAR(255)` | `string` | Text | `L2` |
| 7 | Requested Job Title | `text` | `VARCHAR(255)` | `string` | Text | `Finance Analyst` |
| 8 | Requested Grade | `text` | `VARCHAR(255)` | `string` | Text | `L3` |
| 9 | Requested By | `text` | `VARCHAR(255)` | `string` | Text | `Example Manager` |
| 10 | Justification | `text` | `VARCHAR(255)` | `string` | Text | `Consistent delivery over 12 months` |
| 11 | Linked Performance Review | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `REV-2026-Q1` |
| 12 | OKR Score | `number` | `NUMERIC` | `number` | Number | `0.7` |
| 13 | Behaviour Score | `number` | `NUMERIC` | `number` | Number | `4` |
| 14 | Courses Completed | `text` | `VARCHAR(255)` | `string` | Text | `Advanced SQL, Workplace Safety` |
| 15 | Time in Role (Months) | `number` | `NUMERIC` | `number` | Number | `18` |
| 16 | Criteria Met | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 17 | Current Salary | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `1450000.00` |
| 18 | Proposed Salary | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `1624000.00` |
| 19 | Currency | `text` | `VARCHAR(255)` | `string` | Text | `INR` |
| 20 | Increase % | `number` | `NUMERIC` | `number` | Number | `12` |
| 21 | Approver | `text` | `VARCHAR(255)` | `string` | Text | `Example Approver` |
| 22 | Decision | `text` | `VARCHAR(255)` | `string` | Text | `Pending` |
| 23 | Effective Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 24 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Under Review` |
| 25 | Upgrade ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

## Select Options

**Request Type**

```
Promotion | Grade Upgrade | Role Change | Salary Revision
```
**Status**

```
Submitted | Under Review | Approved | Declined | Implemented
```

## Relations

Link fields: `Linked Performance Review`

## Examples

**Prompt**

```
Promotions happen over email and the reasoning is lost.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Who can request?
> **A:** Line managers.
>
> **Q:** Criteria?
> **A:** Performance and time in role.
>
> **Q:** How often?
> **A:** Twice a year.

**Recommended next step** - offered, not built:

> Require a written request with evidence, route it by grade, and record the decision and effective date as one object.
>
> Workflow: Request submitted → Criteria check → Approval → Decision → People and payroll update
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
- Does not decide promotions or change pay. It records and routes the request.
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
I want to set up promotion, grade upgrade, role change and salary revision requests for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

Draft requests may have unknown scores, salary proposal, criteria or effective date; do not force fabricated values. Increase % is `100 * (proposed - current) / current`, only for the same currency/pay period and current > 0; otherwise null/unknown. Record score scale and rubric separately (0.7 and 4 are not comparable units). Enforce nonnegative salary and months during imports; Notion checkbox cannot represent unknown criteria. Decision/criteria conflicts require a documented exception owner, not an automated recommendation. Approval metadata does not authorize payroll changes. The performance-review reference is a logical relation requiring a real target key/mapping; companion import skills are optional and unbundled.
