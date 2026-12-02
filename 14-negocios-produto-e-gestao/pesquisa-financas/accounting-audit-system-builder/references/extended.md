# Conteúdo modularizado

## Best Practices

- Route on the cycle stage the user described, not on the module you expect them to want.
- One question per message. A batched intake reads as a form and gets guessed at.
- Recommend at most three modules, each with a one-line reason.
- Keep each module intake separate - do not merge two modules into one questionnaire.
- Let the module skill own its schema. Never restate a field list here.
- Say plainly when a step is a qualified auditor's job, a chartered accountant's job, or
  a tax decision the user has to make.

## Limitations

- Routing only. It does not build, compare or merge schemas, and it does not post entries.
- It cannot judge local compliance. VAT, TDS, payroll and audit rules vary by country and
  change. Nothing here is tax or legal advice.
- It does not do the audit. Audit preparation is document assembly; only a qualified
  auditor opines on the financials.
- It cannot pick software for you. It structures the evaluation; the decision and the
  cost sit with the business.
- 100 near-identical skills is a lot of catalog surface. Prefer this router.

## Security & Safety Notes

- Ask for transaction counts, tax registrations and software names only. Never ask for
  bank account numbers, PAN copies, salary figures or customer contact details.
- This skill runs no commands, calls no APIs, and writes no files.
- Documentation examples use fictional rows, never real records. Emitted templates
  stay empty unless the user requests examples; real data is the user to enter.
- Audit files, tax filings and statutory records are sensitive. Modules touching them
  carry an explicit human-review requirement in their own skill file.
- Anything reaching a tax authority or an auditor needs a qualified human sign-off before
  it is submitted.

## Common Pitfalls

- **Problem:** it recommends a module the user never asked about, with no reason given.
  **Solution:** every recommended module carries a one-line reason tied to what the user
  said, and anything ungrounded is offered as a question rather than a finding.
- **Problem:** it treats an unstated answer as fact.
  **Solution:** record it as unknown and keep going; never fill a gap with a guess.
- **Problem:** it treats a receipt as income because money arrived.
  **Solution:** the route goes to `receipt-accounting`, which forces receipt type and
  invoice allocation before anything reaches the sales book.
- **Problem:** a module is generated with real party names or bank details in it.
  **Solution:** placeholders only - `Northwind Traders`, `2026-01-15`, masked accounts.

## Related Skills

- [Module Catalog](https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md) - find the relevant module, then read its skill.
- @expense-management - operational expense claims, upstream of `expense-accounting`.
- @tax-register - the tax filing calendar, upstream of `tds-booking-payment`.
- @notification-reminder-hub - turns due dates across these modules into reminders.

## Reusable Prompt

```
I run a [size] [trading/service] business and need help with [accounting stage].
Ask me up to 4 short questions, one at a time, and only about what I have not said.
Then recommend the 2 or 3 modules that fit, and wait for me to pick before building.
```
