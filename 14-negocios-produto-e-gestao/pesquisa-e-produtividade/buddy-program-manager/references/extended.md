# Conteúdo modularizado

```
New joiners feel lost in week one and nobody notices.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many new joiners?
> **A:** Two or three a month.
>
> **Q:** How long should it run?
> **A:** 30 days.
>
> **Q:** Do you track it now?
> **A:** No.

**Recommended next step** - offered, not built:

> Match buddies by department and timezone, then track a small number of check-ins. Do not build a scoring system for it.
>
> Workflow: New joiner → Buddy match → Check-ins → Feedback → Buddy recognition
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
- Does not assign buddies automatically or send reminders without a connected tool.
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


## Buddy Programme Matching Rules

Treat a buddy match as a supported assignment, not as a performance judgement. Confirm the participant consent, start date, time zone, language, accessibility needs, manager boundary, and preferred contact cadence before proposing a match. Keep the rationale for a match separate from personal data, and never infer compatibility from protected characteristics.

Track each check-in as an event with date, channel, attendance, topics raised, agreed next step, and escalation owner. A missed check-in is not evidence of disengagement; record the attempt and ask the participant what support is needed. Close a match only after both participants have a documented end date or an approved reassignment.


## Check-in Conversation Guide

A first check-in confirms role context, onboarding goals, boundaries, preferred channels, accessibility needs, and what must remain private. A later check-in records what was tried, what blocked progress, what support the participant requested, and the next mutually agreed action. Avoid collecting sensitive personal stories when a simple support status is enough.

Use a neutral status vocabulary: `planned`, `scheduled`, `held`, `rescheduled`, `missed`, `escalated`, and `closed`. A manager escalation requires the participant's permission unless an explicit safety or policy exception applies; record the exception and the minimum necessary detail.

## Related Skills

- [Module Catalog](https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md) - find the relevant module, then read its skill.
- @people-directory - the employee master record most modules link to.
- @notification-reminder-hub - turns due dates in this module into reminders.

## Reusable Prompt

```
I want to set up peer support for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, output CSV, SQL DDL, JSON Schema, a Notion property mapping or an Excel workbook. Data only.
```

