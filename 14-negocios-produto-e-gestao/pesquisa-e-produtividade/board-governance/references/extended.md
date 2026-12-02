# Conteúdo modularizado

**Item Type**

```
Resolution | Action Item | Risk | Agenda | Minutes | Update
```
**Risk Level**

```
Low | Medium | High | Critical
```
**Confidential**

```
Public | Internal | Restricted | Highly Restricted
```
**Status**

```
Proposed | Discussed | Approved | Actioned | Closed
```

## Relations

Link fields: `Linked Report`

## Examples

**Prompt**

```
Board actions from last year were never followed up.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How often?
> **A:** Quarterly.
>
> **Q:** Any committees?
> **A:** One audit committee.
>
> **Q:** How are minutes handled?
> **A:** Typed up afterwards, filed on a drive.

**Recommended next step** - offered, not built:

> Keep meetings, papers and decisions as separate records joined by the meeting, and track actions to a due date and an owner.
>
> Workflow: Meeting scheduled → Papers circulated → Meeting held → Minutes recorded → Actions tracked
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
- Does not provide legal or governance advice, and cannot replace company secretarial duties.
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


## Board Governance Decision Rules

Keep agenda items, resolutions, votes, conflicts, and follow-up actions as separate records or fields. A quorum result is a fact about the meeting, while a recommendation is an opinion; never infer approval from attendance or from a majority that was not explicitly recorded. Capture the motion wording, proposer, seconder when applicable, voting method, abstentions, recusals, result, and effective date exactly as confirmed.

When preparing a board pack, label draft, circulated, approved, and superseded versions. Link every action to the resolution that created it, assign one accountable owner, and leave due dates empty when the board did not set them. Do not expose confidential papers to a wider audience merely because they appear in the same meeting folder.


## Board Pack Controls

Use a pack index with document title, owner, version, confidentiality, circulation date, and approval state. Distinguish an information paper, a decision paper, a resolution draft, and a post-meeting action log. For each decision paper, capture the decision requested, options considered, material assumptions, conflicts declared, and the exact resolution adopted.

Minutes should record who chaired, who attended, quorum, apologies, declarations, motions, vote counts, recusals, and close time. If a correction is made after circulation, issue a new version and retain the prior version as superseded evidence. Never overwrite an approved minute with a draft.

## Related Skills

- [Module Catalog](https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md) - find the relevant module, then read its skill.
- @people-directory - the employee master record most modules link to.
- @notification-reminder-hub - turns due dates in this module into reminders.

## Reusable Prompt

```
I want to set up board meetings, resolutions, action items and risk register for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

