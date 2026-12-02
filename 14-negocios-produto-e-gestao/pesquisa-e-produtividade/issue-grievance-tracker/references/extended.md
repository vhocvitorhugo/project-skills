# Conteúdo modularizado


```markdown
| CSV column | Notion property | Set after import |
|---|---|---|
| Issue Title | Title | Use as the database title |
| Issue Type | Select (add options after import) | Convert to Select, add options: "Conduct", "Harassment", "Discrimination", "Safety", "Pay", "Workplace", "Other" |
| Raised By | Text | Leave as Text |
| Anonymous | Checkbox | Convert to Checkbox |
| Against (Person or Team) | Text | Leave as Text |
| Department | Text | Leave as Text |
| Date Raised | Date | Convert to Date |
| Related Policy | Text | Leave as Text |
| Severity | Select (add options after import) | Convert to Select, add options: "Low", "Medium", "High", "Critical" |
| Description | Text | Leave as Text |
| Assigned To | Text | Leave as Text |
| Investigation Notes | Text | Leave as Text |
| Action Taken | Text | Leave as Text |
| Linked Disciplinary Case | Relation (link to the target database) | Convert to Relation, link to the target database |
| Resolution Date | Date | Convert to Date |
| Days Open | Number | Convert to Number |
| Confidential | Select (add options after import) | Convert to Select, add options: "Restricted", "Highly Restricted" |
| Status | Select (add options after import) | Convert to Select, add options: "Logged", "Under Review", "Investigating", "Resolved", "Escalated", "Closed" |
| Issue ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`,
and anything pointing at another table stays `relation`.

## Field Reference

`Resolution Date` may be absent before the relevant lifecycle stage or when no verified source exists. Do not invent values to satisfy a schema.

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Issue Title | `text` | `VARCHAR(255)` | `string` | Text | `Client escalation after missed milestone` |
| 2 | Issue Type | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Conduct` |
| 3 | Raised By | `text` | `VARCHAR(255)` | `string` | Text | `Example Reporter` |
| 4 | Anonymous | `checkbox` | `BOOLEAN` | `boolean` | Checkbox | `FALSE` |
| 5 | Against (Person or Team) | `text` | `VARCHAR(255)` | `string` | Text | `Example Subject` |
| 6 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 7 | Date Raised | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 8 | Related Policy | `text` | `VARCHAR(255)` | `string` | Text | `Code of Conduct` |
| 9 | Severity | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Medium` |
| 10 | Description | `long_text` | `TEXT` | `string` | Text | `Repeated late status updates to the client after a missed milestone, raised by the account team.` |
| 11 | Assigned To | `text` | `VARCHAR(255)` | `string` | Text | `Example Case Owner` |
| 12 | Investigation Notes | `long_text` | `TEXT` | `string` | Text | `Witness statements collected. Meeting held with both parties.` |
| 13 | Action Taken | `text` | `VARCHAR(255)` | `string` | Text | `Synthetic outcome recorded after authorized human review.` |
| 14 | Linked Disciplinary Case | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `CASE-EXAMPLE-004` |
| 15 | Resolution Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-19` |
| 16 | Days Open | `integer` | `INTEGER` | `integer` | Number | `4` |
| 17 | Confidential | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Restricted` |
| 18 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Resolved` |
| 19 | Issue ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

An Anonymous flag does not guarantee anonymity: omit Raised By and identifying details from shared views, restrict intake logs and attachments, and do not infer or expose the reporter. Default case visibility to Restricted; a confidentiality label is not an access-control mechanism. Store detailed evidence separately with role-based access, retention and an audit trail; a general team Notion database may be unsuitable. Record allegations as unverified until an independent human review resolves them. Do not automatically create a PIP or disciplinary action from a complaint. Days Open is the calendar-day difference between Date Raised and Resolution Date, or an explicitly recorded as-of date for open cases; leave unknown rather than inventing it. Do not promise absolute secrecy, guaranteed deletion or automatic emergency handling.

## Select Options

**Issue Type**

```
Conduct | Harassment | Discrimination | Safety | Pay | Workplace | Other
```
**Severity**

```
Low | Medium | High | Critical
```
**Confidential**

```
Restricted | Highly Restricted
```
**Status**

```
Logged | Under Review | Investigating | Resolved | Escalated | Closed
```

## Relations

Link fields: `Linked Disciplinary Case`

## Examples

**Prompt**

```
A complaint came in verbally and we handled it without a record.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Anonymous?
> **A:** Yes, it must be.
>
> **Q:** Who investigates?
> **A:** HR.
>
> **Q:** SLA days?
> **A:** Two days to triage.

**Recommended next step** - offered, not built:

> Log the complaint first with a severity and an owner, then decide if a linked disciplinary case is needed.
>
> Workflow: Complaint raised → Triage → Investigation → Action taken → Closure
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
- Does not investigate, adjudicate or notify anyone. It records the process.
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
I want to set up code of conduct issues, internal complaints and workplace problems for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

