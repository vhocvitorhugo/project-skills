# Conteúdo modularizado

**Why this one:** The day book is where a missing or duplicated entry becomes visible, and
everything else in the cash cycle is downstream of the balance agreeing at day end. Keeping the
movement rows and the day-end control row in one model - separated by `Row Type` rather than by
guesswork - is what lets the day be proved from itself. Separate linked movement and summary tables are also valid; in this single-table model the row discriminator prevents treating a summary as another movement.

**Workflow:** Receipt or payment recorded from voucher → Booked to cash, bank or digital as a
`Movement` row → Running balance updated → Duplicate and missing entries checked → `Day Summary`
row proves previous closing plus movement equals closing, per book → Difference recorded and marked
→ Day-end balance verified and reviewed → Day closed

### Step 5 - Build only on request

Once the user asks for it, derive the fields from one canonical field list and emit the artifacts
as data only. Keep prose outside machine-readable data; provide file links and material limitations separately. A field present in one artifact is present
in all four, in the same order, with the same meaning. Build only what was asked for.

**A selected Notion output is rendered by `notion-manual-import`, so route the
Notion step there.** When the user selects Notion, hand that step to
@notion-manual-import: it holds the CSV, the property
mapping, the import steps and the verification checklist, and it renders the Field
Reference below instead of defining a table of its own. Do not restate the mapping
here and do not improvise the import steps. Manual CSV and mapping outputs need no
connection. For requested workspace changes, follow the shared contract: verify actual
tool access and the target before writing. A user saying "connected" is not tool evidence.
Never ask for a Notion password or token.

See [artifact examples](references/how-it-works.md#artifact-examples) for CSV, PostgreSQL DDL, JSON Schema and Notion mapping generated from the same field model.

The linked rows are documentation examples only. Emit empty templates unless the user explicitly requests examples. Money stays `currency`, dates stay `date`, and
anything pointing at another table stays `relation`. Every option list below is a starting set -
add options after import, and use the values the business already uses.

**The internal-consistency check, run before the artifacts go out.** On the design as proposed,
and again on the four artifacts as written:

- Does every rule have a matching example, and does every example obey every rule?
- Does every field mean the same thing in the CSV, the SQL, the JSON Schema and the Notion
  mapping - same type, same meaning, same position in the list?
- Is any field present in one artifact and missing, renamed or retyped in another?
- Does any single field carry two meanings, and is `Row Type` what separates them?
- Does a stated check have a field that records its result? A check with no field is a claim.
- Does the debit/credit statement match the `Debit/Credit Presentation` field, or has a universal
  rule crept into the model?

See the [How It Works](references/how-it-works.md) reference for the rest of this section.
## Examples

**Prompt**

```
We cannot tell at the end of the day whether the bank balance is right, and twice we found the
same payment entered twice.
```

**Context first** - one question per message, nothing already answered:

> **Q:** Which books do you keep separate in the day book?
> **A:** Bank and one Fonepay number. Cash is in the drawer.
>
> **Q:** Who writes the entries?
> **A:** My accounts person, from the vouchers, in the evening.
>
> **Q:** What do you check before the day is closed?
> **A:** Against the bank statement once a month. The cash just goes in the drawer.

**Recommended next step** - offered, not built:

> One day book carrying both row types: a `Movement` row per receipt and per payment with a
> `Book Section` naming cash, bank or digital, and a `Day Summary` row per day carrying that day's
> opening and closing balances and totals for all three books, plus a `Balance Difference` and a
> `Reconciliation Status` on the day row.
>
> Workflow: Receipt or payment recorded from voucher → Booked to cash, bank or digital as a
> `Movement` row → Running balance updated → Duplicate and missing entries checked → `Day Summary`
> row proves previous closing plus movement equals closing, per book → Difference recorded and
> marked → Day-end balance verified and reviewed → Day closed
>
> Want the CSV, SQL, JSON Schema and Notion mapping for this?


See the [Best Practices](references/best-practices.md) reference for the full guidance.

## Limitations

- Empty template only. It does not post entries, move money or connect to a bank feed.
- The debit/credit presentation cannot be settled by this skill. It follows whatever the
  business's software produces, so read the format out of the software and write it into
  `Debit/Credit Presentation` rather than assuming one.
- The six balance columns are entered, not computed. The identity on a `Day Summary` row is what
  tests them, and `Balance Difference` is what records the test failing - so a book that is never
  tested is a book that never finds its own errors.
- `Balance Difference` holds the total across the three books. A break in more than one book
  cannot be attributed from that column alone, so per-book figures go in `Notes`.
- A day book is a record of what was entered, not proof that it was correct. The proof comes from
  the supporting document, which is why the source link and the voucher number are on every row.
- Digital wallet balances settle late against some aggregators, so a same-day agreement is not
  always possible. `Reconciliation Status` = `Unknown` exists for that, and it is an honest answer.
- Reconciliation against the bank statement is a separate routine; this table records that it was
  done, not what it found.
- It records a duplicate; it does not delete one, and it does not decide which of two identical
  entries is the mistaken one.
- Notion CSV imports do not automatically resolve relation IDs. Import both databases, create the relation property and explicitly map each source reference to the correct target page; verify links after conversion.
- Select options are a starting set. Rename them to match how the business talks.
- No automation, reminders or sync. Those need the integration layer.
- Legal, tax and HR review is still required before this drives real decisions.


See the [Security & Safety Notes](references/security-safety-notes.md) reference for the full guidance.

