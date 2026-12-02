# Conteúdo modularizado

```
1 - Beginner | 2 - Basic | 3 - Proficient | 4 - Advanced | 5 - Expert
```

## Relations

Link fields: none

`Linked Skill Area` is text, not a relation. It holds a reference such as `SKL-EXAMPLE-001`.
The `skill-gap-analysis` table is a separate skill and is not created by this build, so there
is no target database to link to. It becomes a real foreign key only after an appropriate stable-key target is identified and the constraint is explicitly created; merely building a second table does not enforce a relationship.

## Examples

**Prompt**

```
We want a consistent way to describe what good looks like per role.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Which roles need a competency model?
> **A:** Delivery and support.
>
> **Q:** Do you mean job grades (Grade Level) or proficiency (Expected Level)?
> **A:** Proficiency.
>
> **Q:** Who assesses?
> **A:** The manager.

**Recommended next step** - offered, not built:

> Define a small set of proficiency levels and attach each competency to Delivery and support.
> Assessment is by the manager. Proficiency labels are Unknown until named.
>
> Workflow: Roles → Competencies → Level expectations → Assessment
>
> Want the CSV, SQL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Keep display names identical across CSV and JSON; document normalized SQL identifiers.
- Do not type `Linked Skill Area` as a Notion Relation; the target table is not in this build.
- If the user requests an example row, keep it obviously fake so nobody imports it as real data.
- Do not treat Grade Level and Expected Level as the same question.

## Limitations

- Empty template only. It does not compute payroll, tax, leave balances or KPIs.
- Select options are a starting set. Rename them to match how the business talks.
- No automation, reminders or sync. Those need the integration layer.
- Does not assess or certify competence.
- Legal, tax and HR review is still required before this drives real decisions.

## Security & Safety Notes

- Never fill in real names, salaries, medical or banking data. Placeholders only.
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
- **Problem:** "How many levels?" was answered as four, then the five-level starting set was emitted.
  **Solution:** emit the confirmed labels; keep the starting set only when the user did not name theirs.

## Related Skills

- [Module Catalog](https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md) - find the relevant module, then read its skill.
- @skill-gap-analysis - actual vs expected for a named person; this skill stores expected
  levels per role, not a person's gap.

## Reusable Prompt

```
I want to set up skill levels for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```
