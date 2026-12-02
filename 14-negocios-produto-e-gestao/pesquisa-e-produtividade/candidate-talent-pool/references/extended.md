# Conteúdo modularizado

| 10 | Consent Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Granted` |
| 11 | Consent Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-05` |
| 12 | Re-engage Date | `date` | `DATE` | `string, format: date` | Date | `2026-07-01` |
| 13 | Referred By | `text` | `VARCHAR(255)` | `string` | Text | `Example Referrer` |
| 14 | Skills | `text` | `VARCHAR(255)` | `string` | Text | `Python, SQL, Stakeholder Management` |
| 15 | Source | `text` | `VARCHAR(255)` | `string` | Text | `Referral` |
| 16 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Active` |
| 17 | Target Role | `text` | `VARCHAR(255)` | `string` | Text | `Delivery Manager` |

## Select Options

**Consent Status**

```
Not recorded | Granted | Declined
```

Only `Granted` unlocks a `Re-engage Date`. A verbal agreement without an auditable record must remain `Not recorded` under this workflow; record its scope and evidence before changing the field, so the gap stays visible instead of becoming a silent yes.

**Status**

```
Active | Contacted | Interested | Not Now | Closed
```

## Relations

Link fields: none

## Examples

**Prompt**

```
We keep losing good candidates we rejected 6 months ago.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Which roles?
> **A:** Delivery and support.
>
> **Q:** How long to keep?
> **A:** 12 months.
>
> **Q:** Do you have consent?
> **A:** Not written down.

**Recommended next step** - offered, not built:

> Keep a warm pool with consent and a re-engage date. It is a contact list with a purpose, not a resume archive.
>
> Workflow: Candidate added → Consent → Re-engage date → Reminder → Reopen role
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
- Does not source candidates or send outreach on your behalf.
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
- Consent to re-contact a rejected candidate is a legal question, not a data field you
  can infer. Record only what the candidate actually agreed to, and route the decision to
  a human.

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
- **Problem:** a re-engagement list built from a pool with no recorded consent.
  **Solution:** the conservative re-contact gate is unmet; legal basis depends on jurisdiction and purpose. Block on `Consent Status` and report the count instead of emitting dates.


## Candidate Pool Consent Rules

Store only the candidate information needed for the stated recruiting purpose. Record consent source, scope, date, expiry or review date, communication preference, and lawful retention basis separately from skills and stage. A referral or public profile is not blanket consent for every future role; ask before re-engaging outside the confirmed scope.

Restrict access by recruiting need, keep rejection reasons factual and job-related, and never encode protected characteristics or inferred health, family, or immigration details. When a candidate asks to withdraw, mark the request and stop outreach while preserving only the minimum audit evidence required by policy. A pool status is administrative metadata, not a quality or employability score.

## Related Skills

- [Module Catalog](https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md) - find the relevant module, then read its skill.
- @people-directory - the employee master record most modules link to.
- @notification-reminder-hub - turns due dates in this module into reminders.

## Reusable Prompt

```
I want to set up prospect database for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```


Granted is a workflow condition, not proof of lawful consent or an instruction to contact someone. Enforce date/scope checks in import validation too; Notion select fields alone do not enforce the SQL/JSON rules. `updated_at` needs an application update or trigger. Candidate identifiers differ between generated SQL IDs and preserved external IDs; map them explicitly. Companion skills are optional and may be unavailable; provide the included manual mapping if absent.
