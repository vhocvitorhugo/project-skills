# Conteúdo modularizado

  "additionalProperties": false,
  "properties": {
      "Feedback ID": { "type": "integer" },
      "Feedback Type": { "type": "string" },
      "Feedback Subject": { "type": "string" },
      "Reviewer": { "type": "string" },
      "Visibility Mode": { "type": "string" },
      "Review Cycle": { "type": "string" },
      "Submitted Date": { "type": "string", "format": "date" },
      "Status": { "type": "string" },
      "Due Date": { "type": "string", "format": "date" },
      "Score": { "type": "number" },
      "Comments": { "type": "string" }
  },
  "required": [
      "Feedback Type",
      "Visibility Mode",
      "Status"
  ]
}
```

**Notion.** A mapping table, not a build. Convert properties after import.

```markdown
| CSV column | Notion property | Set after import |
|---|---|---|
| Feedback ID | Title | Use as the database title |
| Feedback Type | Select (add options after import) | Convert to Select, add options: "Self", "Peer", "Manager", "Direct Report", "Cross Functional" |
| Feedback Subject | Text | Leave as Text |
| Reviewer | Text | Leave as Text |
| Visibility Mode | Select (add options after import) | Convert to Select, add options: "Identified", "Confidential", "Anonymous" |
| Review Cycle | Text | Leave as Text |
| Submitted Date | Date | Convert to Date |
| Status | Select (add options after import) | Convert to Select, add options: "Not Launched", "Collecting", "Consolidated", "Shared", "Closed" |
| Due Date | Date | Convert to Date |
| Score | Number | Convert to Number |
| Comments | Text | Leave as Text |
```

Notion's own auto-ID is platform-specific and does not replace the canonical `Feedback ID`. Use
one as the Notion primary column and the other as a business reference, and say which is which.

**Inline versus file.** Inline output returns the artifact in the message. File output returns the
link. Do not mix: never return a link when inline data was requested, or inline data when a file
was requested.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Feedback ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Title (render imported IDs as text) | `(blank)` |
| 2 | Feedback Type | `select` | `VARCHAR(100) NOT NULL` | `string` | Select (add options after import) | `Peer` |
| 3 | Feedback Subject | `text` | `VARCHAR(255)` | `string` | Text | `Example Subject 01` |
| 4 | Reviewer | `text` | `VARCHAR(255)` | `string` | Text | `Example Reviewer` |
| 5 | Visibility Mode | `select` | `VARCHAR(100) NOT NULL` | `string` | Select (add options after import) | `Identified` |
| 6 | Review Cycle | `text` | `VARCHAR(255)` | `string` | Text | `Example Cycle 2026-Q1` |
| 7 | Submitted Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 8 | Status | `select` | `VARCHAR(100) NOT NULL` | `string` | Select (add options after import) | `Collecting` |
| 9 | Due Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-22` |
| 10 | Score | `number` | `NUMERIC` | `number` | Number | `4` |
| 11 | Comments | `long_text` | `TEXT` | `string` | Text | `Example comment recorded to show free text.` |

This table is the single source. CSV header, SQL columns, JSON Schema properties and the Notion
mapping are generated from it, never written by hand.

Three rules govern it:

- **Naming.** One human label plus a machine-safe key, defined once and reused everywhere. The
  key is the label lowercased with non-alphanumerics replaced by `_`.
- **Inclusion.** A field exists only when a confirmed requirement justifies it. This is why the
  list is short.
- **Deduplication.** Before emitting any artifact, collapse semantically equivalent fields. One
  identity, one field. A second identifier for the same record is a duplicate unless the user
  asked for a human-readable reference alongside the system key.

`created_at` and `updated_at` are the only artifact-only additions. They are technical metadata,
not business fields, and are labelled as such.

## Select Options

These lists are a documented shape, not a confirmed taxonomy. The Notion column always says
"add options after import". If the user supplied their own values, theirs win and these are
replaced. Never present them as the business's confirmed options.

**Feedback Type**

```
Self | Peer | Manager | Direct Report | Cross Functional
```

**Visibility Mode**

```
Identified | Confidential | Anonymous
```

**Status**

```
Not Launched | Collecting | Consolidated | Shared | Closed
```

The Status list is an illustrative lifecycle. If the process has no status field, omit it consistently from CSV, SQL, JSON Schema (including `required`) and Notion. The displayed three-field required set applies only to the illustrated schema, not every generated response model.

## Relations

No relation fields. `Feedback Subject` is text, not a relation, because the subject type is
whatever the user says it is and no target database is guaranteed to exist. If the user confirms
a subject directory in the same artifact set, model it as a relation then, and keep the target
`VARCHAR(255)` with a comment in SQL.

## Scoring Configuration

Not a table. It is configuration, stored outside the response row. Hold it only when the user
confirms scoring, and report each unset input as `Unknown` rather than assuming a default:

| Setting | Needed before any overall figure exists |
|---|---|
| Scale | The permitted values and their meaning |
| Included scores | Which fields are counted |
| Weights | Per-field weights, or explicit `equal` |
| Missing-score behavior | Exclude, or count as zero |
| Not-applicable handling | Distinct from missing: `N/A` is a deliberate answer |
| Rounding | Decimal places, and whether it rounds at the end only |

`Not Applicable` is a value the reviewer chose. Keep it distinct from a missing or unanswered
score; a missing score and a deliberate `N/A` must never collapse into the same result.

An overall figure is computed from these settings, never stored on the response row. Do not show
a worked example overall figure unless the formula, the inputs and the rounding are all shown
beside it and reconcile exactly.

## Examples

**Prompt**

```
We have 12 people and want managers and peers to give anonymous feedback.
```

**Context first** - one question per message, nothing already answered:

> **Q:** What is the feedback for?
> **A:** Performance and team improvement.
>
> **Q:** How do you collect it today?
> **A:** Google Forms and Sheets.
>
> **Q:** Scores, comments or both?
> **A:** Both.
>
> **Q:** The scale and the weighting are not set yet. What values do reviewers pick from, and do
> the areas weigh equally?
> **A:** Five point scale, all equal.
>
> **Q:** What happens after collection closes?
> **A:** A manager reads the summary, then we discuss it.

**Recommended next step** - offered, not built. The workflow below is generated from the two
process facts supplied, not carried over from a template:

> Keep the existing collection tool and add an analysis layer, since collection already works.
> Scores only become useful once the scale is set, which it now is: five points, areas weighted
> equally.
>
> Workflow: Google Form to Sheet, manager reads the summary, team discussion
>
> Included scores, missing-score behavior, not-applicable handling and rounding remain `Unknown`;
> do not compute an overall score. A template can still represent the confirmed fields.

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Generate every artifact from the Field Reference, then confirm they agree.
- Ask which field each optional one replaces, and drop the rest.
- Keep an overall figure out of the response row.
- If the user asks for an example row, keep every value obviously fake so nobody imports it.

## Limitations

- Emits empty templates. It does not run collection, reminders, sync or scheduling.
- Does not compute payroll, tax, leave balances, tax treatment or employment decisions.
- Scoring is configuration, not automation: this skill does not calculate, aggregate or rank
  reviewers.
- Notion mapping assumes properties are converted after import.
- Select options are a shape. They do not become the business's taxonomy until confirmed.
- Does not replace HR or legal review, and makes no employment decision.

## Security & Safety Notes

- Never supply a real name, contact detail, identifier, amount or date as an example. Example
  values only, and identifiers use the `-EXAMPLE-` pattern.
- Artifacts are templates by default and carry no real person data. If the user pastes real
  feedback data, build the template and do not retain or reproduce unnecessary sensitive content
  from it.
- Where a user holds a stored copy of pasted data, suggest they remove sensitive information from
  their own records and settings where appropriate. Do not claim to have deleted anything.
- In `Anonymous` mode, leave `Reviewer` blank. Never infer or reconstruct identity.
- Warn that free-text comments can identify a reviewer through content, in any visibility mode.
- Suppress an aggregated result when the number of contributing responses is below a
  configurable minimum. Ask for that minimum; do not pick one silently.
- Human review is required before feedback affects any real person's employment, pay, promotion
  or performance record.

## Common Pitfalls

- **Problem:** a static mapping is described as a completed workspace build.
  **Solution:** deliver manual mappings without a connection; claim a live change only
  after the authorized tool operation succeeds.
- **Problem:** the response row ends up carrying configuration.
  **Solution:** weights, rounding and scale live in Scoring Configuration.
- **Problem:** a field appears because a similar module has it.
  **Solution:** no confirmed requirement, no field.
- **Problem:** a total-like value appears that nobody can reproduce.
  **Solution:** show the formula and the inputs, or show nothing.
- **Problem:** Notion import shows every column as Text.
  **Solution:** that is expected. Apply the property mapping once, after import.

## Related Skills

Informational only. None is required for this skill to run, and a missing one never blocks
execution.

- [Module Catalog](https://github.com/sickn33/agentic-awesome-skills/blob/main/CATALOG.md) - find the relevant module, then read its skill.
- @people-directory - a possible subject source, if the user chooses to model one.
- @notification-reminder-hub - optional, if the user wants due dates turned into reminders.

## Reusable Prompt

```
I want to set up holistic feedback for my company.
Ask me one short question at a time, and only about what I have not already told you.
Then recommend the smallest setup that fits, and wait for me to ask before you build it.
When I ask, derive every requested format from one field list, and give me the data or the link.
```

## Format and scoring boundaries

The displayed formats are illustrative mappings, not a bundled generator or proof that drift cannot occur. Validate emitted output and explicitly map human labels to SQL keys. PostgreSQL timestamp defaults initialize values only; update `updated_at` through application code or a trigger. JSON Schema date formats require a validator configured for format assertion, and required string fields need nonblank validation. Add scale constraints only from the confirmed scoring policy; never silently encode `N/A` as numeric zero. Cross-format null, blank, unknown and absent fields need a documented conversion rule. Spreadsheet-targeted CSV exports must neutralize formula-leading free text for the intended importer while preserving a separately authorized raw-data representation. Anonymous mode also needs collection/tool metadata and small-group controls: blanking the reviewer column alone cannot guarantee anonymity.
