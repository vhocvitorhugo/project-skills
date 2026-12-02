# Conteúdo modularizado

| Section | Select (add options after import) | Convert to Select, add options: "Open", "Problem", "Solution", "Evidence", "Business", "Ask", "Next Step", "Appendix" |
| Slide Title | Text | Leave as Text. The claim the slide makes, not a label like "Overview" |
| Key Message | Text | Leave as Text. One sentence. If the listener repeats only this, the slide worked |
| Bullets | Text | Leave as Text. At most three. Semicolon-separated. Four is too many |
| Visual | Select (add options after import) | Convert to Select, add options: "Photograph", "Chart", "Table", "Diagram", "Screenshot", "Single figure", "Quotation", "None" |
| Speaker Notes | Text | Leave as Text. Written as spoken sentences, not bullet fragments |
| Data Source | Text | Leave as Text. Required for any slide with a number. "Not applicable" is valid only where the slide carries no figure |
| Duration Minutes | Number | Convert to Number, one decimal place. The plan, not a measurement |
| Sensitivity | Select (add options after import) | Convert to Select, add options: "Public", "Internal", "Confidential" |
| Audience | Title | Use as the database title |
| Template Layout | Text | Leave as Text. The layout name from the template, so the build is repeatable |
| Brand Token Applied | Text | Leave as Text. The token names used on this slide, from the design theme |
| Version | Text | Leave as Text |
| Status | Select (add options after import) | Convert to Select, add options: "Outline", "Draft", "In review", "Approved", "Presented" |
| Owner | Text | Leave as Text. Who presents it and who builds it may be two people |
| Notes | Text | Leave as Text |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. `Data Source` reads `Not applicable` only on a
slide that genuinely carries no figure; on any slide with a number it must name where that
number came from.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Slide ID | `id` | `BIGINT PRIMARY KEY` | `integer` | Text or Notion auto-ID | `(blank)` |
| 2 | Slide Number | `number` | `INTEGER` | `integer` | Number | `1` |
| 3 | Section | `select` | `VARCHAR(100)` | `string` | Select | `Open` |
| 4 | Slide Title | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 5 | Key Message | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 6 | Bullets | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 7 | Visual | `select` | `VARCHAR(255)` | `string` | Select | `Photograph` |
| 8 | Speaker Notes | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 9 | Data Source | `text` | `VARCHAR(255)` | `string` | Text | `Not applicable` |
| 10 | Duration Minutes | `number` | `NUMERIC(4,1)` | `number` | Number | `1.5` |
| 11 | Sensitivity | `select` | `VARCHAR(50)` | `string` | Select | `Public` |
| 12 | Audience | `text` | `VARCHAR(100)` | `string` | Text | *(blank)* |
| 13 | Template Layout | `text` | `VARCHAR(100)` | `string` | Text | *(blank)* |
| 14 | Brand Token Applied | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 15 | Version | `text` | `VARCHAR(50)` | `string` | Text | `1.0` |
| 16 | Status | `select` | `VARCHAR(50)` | `string` | Select | `Draft` |
| 17 | Owner | `text` | `VARCHAR(255)` | `string` | Text | `Unknown` |
| 18 | Notes | `long_text` | `TEXT` | `string` | Text | *(blank)* |

## Select Options

**Section** - the eight sections a ten-slide business deck divides into. `Ask` is not
optional: if the deck has no ask slide, the presentation had no purpose.

```
Open | Problem | Solution | Evidence | Business | Ask | Next Step | Appendix
```

**Visual** - one per slide, and `None` is allowed only for a title or a section break. A
chart that says nothing is decoration; delete it.

```
Photograph | Chart | Table | Diagram | Screenshot | Single figure | Quotation | None
```

**Sensitivity** - `Confidential` slides must not go into a version that is emailed to
everyone, and a redacted public version is a different version, not the same one with a
slide hidden.

```
Public | Internal | Confidential
```

**Status** - `Presented` closes the loop, so the register shows what was actually shown
and when.

```
Outline | Draft | In review | Approved | Presented
```

## Relations

None standalone. `Brand Token Applied` names tokens from `design-theme-guide`; confirm
whether the business wants that joined. `Data Source` may name a table in
`seo-directory-backlinks` or a metric in an analytics tool - a text reference unless the
business confirms a live join.

## The ten-slide structure

The recommended shape. Adapt it, but keep the order of the ask and the next step.

| # | Section | The job | What earns it |
|---:|---|---|---|
| 1 | Open | Earn attention with something true | A real customer, a real problem, a real photograph. Not a logo animation |
| 2 | Problem | State the problem in the audience's words | The problem they have already told the business about, in their phrasing |
| 3 | Solution | What the business does about it, in one sentence | Plain language, no jargon, no product names nobody outside knows |
| 4 | Solution | How it works | A diagram or three steps. The most-underused slide in most decks |
| 5 | Evidence | It works - for a real customer | A photograph, a quotation, a result. Named only with permission |
| 6 | Evidence | It works at scale | The numbers, each with a source. Or "we are early" and say so |
| 7 | Business | How the business works | Prices, capacity, team, area covered, hours |
| 8 | Business | Why this business and not another | The differentiator, stated as a fact rather than a claim |
| 9 | Ask | What is being asked for, and by when | The specific thing - money, a decision, a trial, an introduction - and the date |
| 10 | Next Step | Exactly what happens next, and who does it | A name, an action, a date. The slide that makes the meeting worth having |

Appendix: anything a technically-minded listener may ask about, so it is available and
does not derail the ten.

## Examples

**Prompt**

```
Our bank wants a five-minute presentation on Monday. There is an existing 30-slide
template that has been used for other loans. We have no idea what to put in it.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Who is this presentation for, and what do you want them to decide or do
> afterwards?
> **A:** Our bank manager. We want the loan approved.
>
> **Q:** How long is the slot, and how many slides does the template expect?
> **A:** Five minutes. The template has about 20 slides but we can cut.
>
> **Q:** What can you show - revenue, customers, photographs, a process?
> **A:** Two years of revenue, about 400 customers, and a lot of photos of the shop.
>
> **Q:** Is any of it confidential, and is there content that must not appear?
> **A:** The revenue is confidential. No supplier names.
>
> **Q:** Who is presenting, and how much rehearsal time is there?
> **A:** The founder, and we have Sunday.

**Recommended next step** - offered, not built:

> Ten slides on the existing template, not twenty. The first earns attention with the
> 400 customers and a photograph of the shop. Two slides of proof, with the revenue figure
> in the confidential version and removed from the public one. The ask on slide 9 with the
> amount and the date. Slide 10 names who does what by when. Everything a bank might
> interrogate - the accounts, the lease, the loan purpose - goes in the appendix, not the
> ten. Rehearse it Sunday against a timer.
>
> Workflow: Audience and the ask agreed → Ten jobs listed → Evidence mapped to each job →
> Numbers sourced or removed → Speaker notes written → Tokens and layouts applied →
> Rehearsed to time → Appendix built → Hardest questions prepared
>
> Want the CSV, SQL DDL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- One job per slide, and the job written as a sentence in `Key Message`. If two jobs
  cannot both fit in that sentence, it is two slides.
- Slides are not documents. Three bullets, and the detail is in the notes or the appendix.
- Every number has a source on the slide. A figure with no source costs credibility with any
  audience worth having.
- Never invent a projection, a market size or a growth rate. A deck with one made-up number
  in it is a deck that loses the room when that number is questioned.
- Write the speaker notes as sentences the presenter would actually say. Bullet fragments
  in the notes field are a script for reading a slide.
- Plan the timing. Ten slides in fifteen minutes means roughly 90 seconds a slide, and the
  ask and next step get a full minute each.
- Prepare the five hardest questions with written answers, and rehearse those, not the
  slides. The questions are where the decision is made.
- Rehearse standing up, out loud, against a timer, at least once. A deck read silently has
  never been rehearsed.
- Use real photographs of the real premises, team and work. It is the fastest way to look
  like a business that exists.
- Two typefaces, one display and one body, at the sizes the token file defines. Nothing on a
  slide should be smaller than the projector can read.
- Build the public and the confidential versions as two versions, and check what leaked
  into which before either is sent.
- Leave a printed leave-behind and a PDF, never the projector file. A deck is a tool for the
  meeting, not the record.
- After the meeting, write down what was asked. The next deck is usually a third of the work.
- Derive all four artifacts from the field list in this file, never by hand.
- If the user requests an example row, keep it obviously fake so nobody imports it as a real slide.

## Limitations

- This is a content plan. It does not build slides, attach a template, or open a deck
  application.
- It has no access to the business's accounts, analytics, CRM or platform, so it cannot
  source a figure. `Data Source` records where a number came from when the business supplies
  it.
- It cannot build a financial projection. Projections require assumptions, a stated basis
  and a qualified person, and none of that can be invented.
- It cannot design the template. Layout names in `Template Layout` are the names in the
  business's existing template, read from it.
- Deck length depends on the slot, not on a rule. Ten is a recommendation for a 15-minute
  business meeting, not a standard.
- Design tools, animation, video and transitions are out of scope.
- The visual balance of a deck cannot be judged from a table. Someone has to look at the
  slides projected.
- Accessibility of a projected deck - colour contrast, minimum type size, a text version
  supplied, captions on any video - is a real obligation in some contexts and cannot be
  verified here.
- Regulatory or sector-specific content rules, and any investor or lending disclosure
  requirements, are jurisdiction specific. Ask what applies; never supply the wording.
- This skill cannot assess how well the presenter will deliver it. Rehearsal is not a
  content task.

## Security & Safety Notes

- Never invent a figure, a customer name, a date, a price, a market size, a projection or
  an outcome. `Unknown` and blank are correct.
- Never paste real financial statements, payroll figures, customer data or bank details
  into this table. A slide plan is not a safe place for them.
- `Sensitivity` is a control, not a label. A `Confidential` slide in a version emailed to
  everyone is a disclosure, and it cannot be undone.
- Customer photographs, names, quotations and logos used as evidence all need written
  permission. An unnamed customer in a photo is identifiable in a small business.
- Never present a financial projection as a fact, and never present a forecast as a
  commitment. Label it as a projection with its assumptions attached.
- Do not put credentials, account numbers, tax identifiers or internal security detail in
  speaker notes. Notes get shared and screens get photographed.
- If the deck contains anything about an employee's performance, pay or conduct, it is a
  confidential personnel matter and it belongs to `code-of-conduct` and a human reviewer,
  never in a pitch deck.
- If a slide touches a claim about a competitor, it must be factual and sourced. Defamation
  exposure is real and it is not worth a slide.
- Local reads, generation commands, and validation are part of a requested artifact build.
  External writes, messages, provisioning, and publication require authorization for that
  action and target; existing explicit authorization does not need to be repeated.

## Common Pitfalls

- **Problem:** a static mapping is described as a completed workspace build.
  **Solution:** deliver manual mappings without a connection; claim a live change only
  after the authorized tool operation succeeds.
- **Problem:** asked all five questions in one message.
  **Solution:** ask one, wait, and drop any the first answer already covered.
- **Problem:** a 30-slide template became a 28-slide presentation.
  **Solution:** ten jobs, one per slide, and everything else in the appendix. A 28-slide
  deck in a 5-minute slot is a document handed over.
- **Problem:** slide titles read "Overview", "Market", "Solution".
  **Solution:** the title is the claim. "Two years of 40% repeat bookings" beats
  "Business".
- **Problem:** a growth figure on slide 6 with no source.
  **Solution:** source it or remove it. One unsourced number discredits every other number
  in the deck.
- **Problem:** the presenter read the notes word for word.
  **Solution:** notes are what to say, not what to read. Bullets on the slide, sentences in
  the notes, memory in the presenter.
- **Problem:** the ask slide said "We would welcome your support".
  **Solution:** name the amount, the purpose, the date and the next step. A vague ask gets a
  vague answer.
- **Problem:** the confidential revenue slide went into the version emailed to everyone.
  **Solution:** two versions, built separately, and check both before sending.
- **Problem:** the presentation ran five minutes long and the ask was cut.
  **Solution:** plan the timing with the ask protected, and rehearse to a timer. The ask is
  the only part anyone acted on.
- **Problem:** all four artifacts drift apart.
  **Solution:** derive all four from the field list in this file, never by hand.
- **Problem:** Notion import shows every column as Text.
  **Solution:** that is expected. Apply the property mapping table once, after import.


See the [Related Skills](references/related-skills.md) reference for the full guidance.

