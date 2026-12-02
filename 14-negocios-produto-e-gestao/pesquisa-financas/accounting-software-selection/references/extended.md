# Conteúdo modularizado

invoice, VAT purchase, return, payment; stock receipt, issue, warehouse transfer,
adjustment, valuation; BOM, production order, raw-material consumption, finished goods,
wastage/scrap, production cost; service item, customer/project, service invoice, expense
allocation, profitability; VAT, TDS, statutory report, e-billing/CBMS; payroll run, SSF
calculation, payroll accounting entry; users, permissions, approval workflow,
backup/restore; master data, opening balances, opening inventory, reconciliation. A test
nobody ran is `Untested` on that category and `Not Tested` in `Demo Test Result`; the
count actually attempted goes in `Test Transactions Run`.

**Cost, currency and the totals:** Split the cost into the lines the vendor quotes -
licence or subscription, implementation, customization, training, annual renewal, and any
configuration, data migration, hardware, ongoing support, per-user, per-branch or
per-module fee. The row carries columns for the first-year lines this table holds
(`Licence Cost`, `Implementation Cost`, `Customization Cost`, `Training Cost`) and for
`Annual Renewal`; every other quoted line has no column here, so record the amount and
its source in `Evidence/Source` and add it into `First-Year Cost`, or add the columns
deliberately to all four artifacts. Never fold an unquoted cost into `Licence Cost` to
make a total work.

- `First-Year Cost` = `Licence Cost` + `Implementation Cost` + `Customization Cost` + `Training Cost`, plus any other first-year line the vendor quoted.
- `Three-Year TCO` = `First-Year Cost` + (2 x `Annual Renewal`) only when renewal is the complete recurring annual cost, unchanged in years two and three. Otherwise sum the dated recurring components explicitly. Record taxes, currency, user counts, FX assumptions and omitted costs; avoid double-counting a first-year subscription/renewal. Change the horizon and the formula if the business sets a different one, and say which horizon was used.

Calculate a total only when every line in it is a number the business actually holds. If
one line is missing, the total is `Unknown` and stays empty - a total built on a guessed
line is a fabricated price. Where a calculated total does not equal the sum of its parts,
record the difference in `Notes` and say which line is unverified. Never change a
component to force the total to agree.

**Money basis:** every cost field holds a plain number with no currency symbol, recorded
exactly as the quotation states it. **NPR is a default, not a rule** - it applies to a
Nepalese cost unless the user names another currency, and then theirs wins; record which
currency each amount is in, beside the quotation, in `Evidence/Source`. Whether a
quotation is tax-inclusive or tax-exclusive is the vendor's statement and is never
assumed: do not add VAT, do not strip it, do not net a deduction out of a fee. Round once,
at the end - each component is written exactly as quoted, and only `First-Year Cost` and
`Three-Year TCO` are rounded, to two decimal places, after the addition.

**Go-live checklist:** On request, a separate checklist covering finance, sales,
purchasing, inventory, manufacturing, services, payroll, Nepal compliance, security,
migration and training, then user acceptance testing, issue resolution, final
reconciliation, management sign-off, final backup, go-live date and post-go-live support.
It is a list the business carries out with the vendor; nothing on it is done here.

**Controls before a decision is recorded:**

- `Evaluation Status` may be `Evaluated` while some capabilities are `Untested`, and that is legitimate only when `Notes` names them. It may not be `Evaluated` while a Must-have is `Untested`: an untested must-have is tested or downgraded with a reason, never scored around.
- `Selection Decision` may not read `Selected` while `Deal-breaker` is `Yes`, and may not read `Selected` while a Must-have is `Untested`.
- `Selection Decision` and `Rejection Reason` are the business's to write. Summarise the evidence and state the deal-breaker; leave the decision open.
- The score is not the verdict. A high total with a failed Must-have is still a failed Must-have.

If no artifact has already been requested, ask: "Want me to build the CSV, SQL DDL, JSON Schema, Notion mapping, or an Excel
workbook from these confirmed rules?"

### Step 5 - Build only on request

When the user explicitly requests CSV, SQL DDL, JSON Schema, a Notion mapping, or another supported artifact, follow the complete build procedure in [the bundled build-artifacts reference](references/build-artifacts.md). It contains the format-specific templates and calculations; use the canonical field reference and keep example data fictional.

## Field Reference

The canonical 57-field schema, cross-format type mapping, and example values are maintained in [the bundled field-reference document](references/field-reference.md). Keep CSV, SQL, JSON Schema, and Notion outputs aligned to that table; do not invent fields or values.

## Select Options

The import-ready select option lists are maintained in [the bundled select-options reference](references/select-options.md). Use them as starting values and rename them to match the business vocabulary; values supplied by the user take precedence.

## Relations

Link fields: none

This table is standalone. `Software`, `Vendor` and `Evaluated By` are names, not links -
a shortlist legitimately contains packages the business has no register of, and the same
evaluator may score several candidates. `Evidence/Source` holds the reference to a vendor
document, a demonstration or a quotation. It becomes a relation only when the business
also runs a quotation or demo register and the reference points at a real row there; then
add it to all four artifacts deliberately, or keep it as text and say so.

## Examples

**Prompt**

```
We are replacing our accounting package and cannot tell which one actually covers payroll and what it costs over three years.
```

**Context first** - one short question per message, nothing already answered:

> **Q:** Which accounting or ERP packages are on the shortlist?
> **A:** One cloud product and one on-premise product.
>
> **Q:** Is payroll a must-have for the business?
> **A:** It is either a must-have or nothing. I do not know yet - the owner has not said.
>
> **Q:** Does anyone hold a written quotation?
> **A:** One so far. The renewal is not in it.

**Recommended next step** - offered, not built, and naming no winner:

> One evaluation record per shortlisted package, scored on the same capability, cost and
> support fields, with the evidence and the evaluator kept beside the score.
>
> Payroll is still unranked, and the deal-breaker rule needs that ranking before anything
> is scored - so it is the next question, and it changes which of the two candidates can
> survive. The second product has no quotation, so its cost cells stay empty and its
> `Deal-breaker` reads `Unknown` until the renewal is quoted; do not fill either from
> a price we do not hold.
>
> Workflow: Requirements → Candidate Shortlist → Vendor Demo → Standardized Tests → Stakeholder Evaluation → Cost/TCO Review → Business Decision → Configuration → Migration → Training → Go-live
>
> Want the CSV, SQL DDL, JSON Schema and Notion mapping for this?

## Best Practices

- Rank every requirement Must-have, Should-have, Nice-to-have or Not required before scoring anything, so the deal-breaker rule has something to bite on.
- Score every candidate on the same 35 categories and the same demo tests, or the table is a list of opinions rather than a comparison.
- Never write a score without its evidence, and never let a high total carry a failed Must-have. Flag it `Deal-breaker: Yes` and let the business decide.
- Use `Untested` for anything nobody has checked, and never `1 Missing` for it. A capability that was never looked at has no score at all.
- Record the evidence behind the important scores in `Evidence/Source` - what kind of source, and dated - and who supplied it in `Evaluated By`, so a number can be traced back.
- Keep the vendor's documented capability and the evaluator's opinion in different fields. Do not average evaluators into a verdict, and do not turn a score into a recommendation.
- Compare three years, not one, and only from figures the business actually holds. An incomplete cost line means the total is `Unknown`.
- Write an empty cell, never a quoted price nobody has given you, and `Unknown` in `Notes` if a reader needs to know it was checked.
- Build when requested; recommend and offer a build for advice-only requests.
- A batched intake reads as a form and gets guessed at.
- Keep every field name identical across CSV, SQL, JSON Schema and Notion.
- Money fields are `currency`, never `text`. Dates are `date`, never free text.
- If the user requests an example row, keep it obviously fake so nobody imports it as real data.

## Limitations

- Template and evidence-summary support only. It does not run demos or independently verify vendor capability. Arithmetic TCO is possible only from explicitly supplied, complete and comparable cost assumptions.
- It never selects the package. It records the decision the business makes in `Selection Decision`, with `Rejection Reason` and `Deal-breaker` beside it; it does not make the decision and it names no preferred package.
- Not a bookkeeping, tax-filing, legal or procurement system. Quotations, contracts and purchase orders stay in the vendor's own process.
- It cannot verify Nepal IRD, VAT, TDS, e-billing, CBMS or SSF handling for you. Those stay `Untested` until the business holds current evidence from the vendor or the authority.
- It does not confirm that a product does what a vendor page says. That needs a named human verifier and a dated source.
- A go-live checklist is a list the business carries out with the vendor. Chart of accounts, tax configuration, users, inventory, opening balances and the test entry are not done by this skill.
- `Software`, `Vendor` and `Evaluated By` are free text, so a duplicated package or evaluator is a data-entry problem this table cannot catch.
- No relation fields are bundled. Evidence/source text may reference real records; any relation extension must be deliberate and aligned across requested formats.
- Select options are a starting set. Rename them to match how the business talks.
- No automation, reminders or sync. Those need the integration layer.
- Procurement, tax and legal review is still required before this drives a real purchase.

## Security & Safety Notes

- Never invent vendor capabilities, prices, compliance status, demo results or stakeholder scores. If nobody supplied it, it stays `Untested` or the cost cell stays empty, and the gap is recorded in `Notes`.
- Every vendor capability, every price and every compliance claim needs a named human verifier and a dated source before it is recorded as a fact. This skill cannot confirm that a product does what a page says it does, and it must not present an unverified claim as a finding.
- Never claim Nepal IRD, VAT, TDS, e-billing, CBMS or SSF compliance without current evidence from a reliable source. Absence of evidence is not evidence of absence either way.
- Keep the vendor's documented fact and the stakeholder's opinion apart. One field for what the vendor showed, one for what the evaluator thinks of it, and never a blend of the two.
- Never declare a winner or a preferred package, and never record `Selection Decision: Selected` yourself. Summarise the evidence and let the business decide; a score is not a recommendation.
- Record only prices the user actually holds, and keep the currency explicit - NPR unless the user names another, in which case theirs is used and recorded beside the quotation.
- Keep the example row fictional: identifiers use the `-EXAMPLE-` pattern and every name reads `Example ...`. Never paste a real quotation, vendor contact, employee list, PAN or VAT number, bank detail or salary into the chat - generate the template and tell the user to delete the pasted data.
- Local reads, generation commands, and validation are part of a requested artifact build.
  External writes, messages, provisioning, and publication require authorization for that
  action and target; existing explicit authorization does not need to be repeated.
- A purchase this record supports still goes through the business's own procurement, tax and legal review, and the decision is signed off by a named human.

## Common Pitfalls

Use [the bundled common-pitfalls reference](references/common-pitfalls.md) when checking an evaluation or explaining why an artifact must remain incomplete.

## Related Skills

- `accounting-audit-system-builder` - routes to this skill and the other accounting modules.
- @purchase-accounting - the entry flow the chosen package has to support.
- @sales-accounting - the entry flow the chosen package has to support.
- @salary-wage-accounting - the payroll module being evaluated here.
- @tds-booking-payment - the withholding module being evaluated here.
- @monthly-closing-statements - the reporting output being evaluated here.
- @credit-cycle-analysis - the receivables and payables work being evaluated here.

## Reusable Prompt

```
I want you to act as an Accounting and ERP Software Selection Assistant for a Nepalese SME.
Help me evaluate accounting or ERP software before the business chooses one. It may trade, manufacture, provide services, or a combination of these.

Ask only one short question per message, and only about what I have not already told you. Never ask again for something I have already answered. An answer of yes, maybe, same or okay is not an answer to a multiple-choice question - ask me to choose explicitly. Never invent missing information. If I do not know, record it as Unknown and carry on. Never turn Unknown into zero, a low score or a plausible-looking value.

Do not build CSV, SQL DDL, JSON Schema or a Notion mapping until I explicitly ask for it. When I do, build only what I asked for, from one field list, with obviously fictional example data whose identifiers use the -EXAMPLE- pattern.

Rank each requirement Must-have, Should-have, Nice-to-have or Not required. Score every shortlisted package on the same 35 categories, using the same demo tests, on a 1-5 scale where 1 is missing or unusable, 2 major limitations, 3 adequate, 4 strong and 5 comprehensive. Use Untested for anything nobody has checked - it is not 1 Missing - and Not Required for anything the business does not need. Never fabricate a score: a score needs evidence from vendor documentation, a demonstration, a trial, a test transaction, the written quotation, or a named evaluator's assessment, and that evidence goes in Evidence/Source with the source type and the date, and the person in Evaluated By. Keep the vendor's documented capability separate from the evaluator's own opinion, keep each evaluator's view separate, and do not treat an average score as objective truth. If a package fails a Must-have, flag it as a deal-breaker and do not let a high score elsewhere hide it. Deal-breaker reads No only after every Must-have has been tested; until then it is Unknown.

Do not claim Nepal IRD, VAT, TDS, e-billing, CBMS or SSF compliance without cited, current evidence, and leave those fields Untested until the business holds it. Split cost into licence, implementation, customization, training, annual renewal and any configuration, migration, hardware, support, per-user, per-branch or per-module fee, then First-Year Cost and a three-year TCO. Calculate a total only from figures I actually hold; otherwise it is Unknown. Use NPR for costs unless I name another currency, in which case use mine and record it beside the quotation. Never invent a price, and never adjust a component to make a total agree.

Do not independently select a package, declare a winner, state a compliance conclusion or record an approval. Summarise the evidence, name the Must-haves a candidate fails, and leave Selection Decision, Rejection Reason and Deal-breaker for the business. Every vendor capability, price and compliance claim needs a named human verifier and a dated source before it is treated as fact.
```
