# Conteúdo modularizado

  ]
}
```

```markdown
| CSV column | Notion property | Set after import |
|---|---|---|
| Candidate Name | Title | Use as the database title |
| AI Match Score | Number | Convert to Number |
| Department | Text | Leave as Text |
| Email | Email | Convert to Email |
| Experience (Years) | Number | Convert to Number |
| Hired Employee | Relation (link to the target database) | Convert to Relation, link to the target database |
| Interview Date | Date | Convert to Date |
| Interview Score | Number | Convert to Number |
| Interviewer | Text | Leave as Text |
| Notes | Text | Leave as Text |
| Notice Period | Text | Leave as Text |
| Offered Salary | Number (format: currency) | Convert to Number, set format to Currency |
| Currency | Text | Leave as Text |
| Phone | Text | Leave as Text |
| Position | Text | Leave as Text |
| Applied Date | Date | Convert to Date |
| Rec ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
| Resume URL | URL | Convert to URL |
| Salary Expectation | Number (format: currency) | Convert to Number, set format to Currency |
| Source | Text | Leave as Text |
| Stage | Select (add options after import) | Convert to Select, add options: "Applied", "Screening", "Interview", "Offer", "Hired", "Rejected", "Withdrawn" |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`,
and anything pointing at another table stays `relation`.

Applied-stage records may omit experience, salary expectation, interview, offer and hired-employee link when unknown; never infer these values. Hired Employee is a stable employee-record ID populated only after a verified hire, not another person’s name. Keep stage-transition timestamps/history to measure time-to-hire or stalls; Applied Date plus current Stage alone cannot provide durations for each stage. Define salary period/currency and score rubric/provenance before comparing records.

## Field Reference

`AI Match Score`, `Interview Date`, `Interview Score`, `Offered Salary` may be absent before the relevant lifecycle stage or when no verified source exists. Do not invent values to satisfy a schema.

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Candidate Name | `text` | `VARCHAR(255)` | `string` | Text | `Karan Malhotra` |
| 2 | AI Match Score | `number` | `NUMERIC` | `number` | Number | `0.82` |
| 3 | Department | `text` | `VARCHAR(255)` | `string` | Text | `Delivery` |
| 4 | Email | `email` | `VARCHAR(255)` | `string, format: email` | Email | `aarav.sharma@example.com` |
| 5 | Experience (Years) | `number` | `NUMERIC` | `number` | Number | `6` |
| 6 | Hired Employee | `relation` | `VARCHAR(255)` | `string` | Relation (link to the target database) | `Priya Nair` |
| 7 | Interview Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 8 | Interview Score | `number` | `NUMERIC` | `number` | Number | `4` |
| 9 | Interviewer | `text` | `VARCHAR(255)` | `string` | Text | `Sneha Iyer` |
| 10 | Notes | `long_text` | `TEXT` | `string` | Text | `Application received; interview and offer are not yet recorded.` |
| 11 | Notice Period | `text` | `VARCHAR(255)` | `string` | Text | `60 days` |
| 12 | Offered Salary | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `1450000.00` |
| 13 | Currency | `text` | `VARCHAR(255)` | `string` | Text | `INR` |
| 14 | Phone | `text` | `VARCHAR(255)` | `string` | Text | `+91 98xxxxxx21` |
| 15 | Position | `text` | `VARCHAR(255)` | `string` | Text | `Delivery Manager` |
| 16 | Applied Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 17 | Rec ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |
| 18 | Resume URL | `url` | `TEXT` | `string, format: uri` | URL | `https://example.com/cv.pdf` |
| 19 | Salary Expectation | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `1500000.00` |
| 20 | Source | `text` | `VARCHAR(255)` | `string` | Text | `Referral` |
| 21 | Stage | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Applied` |

## Select Options

**Stage**

```
Applied | Screening | Interview | Offer | Hired | Rejected | Withdrawn
```

## Relations

Link fields: `Hired Employee`

## Examples

**Prompt**

```
We have 3 open roles and no idea where candidates are getting stuck.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many rounds?
> **A:** Two rounds.
>
> **Q:** Do you score?
> **A:** Yes, 1 to 5.
>
> **Q:** What do you use today?
> **A:** A shared spreadsheet.

**Recommended next step** - offered, not built:

> A pipeline works as stages with a clear exit criterion. Add scoring only if two interviewers need to compare on the same scale.
>
> Workflow: Apply → Screening → Interview → Offer → Hired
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
- Does not send emails, schedule interviews or parse resumes.
- Legal, tax and HR review is still required before this drives real decisions.

## Security & Safety Notes

`AI Match Score` is optional source data, not a request to score applicants. Record it
only with a supplied method, scale and provenance; leave it blank otherwise. Do not
infer suitability from protected traits or proxies. Hiring decisions require human review.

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
I want to set up full hiring process for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

