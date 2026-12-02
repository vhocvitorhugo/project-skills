# Conteúdo modularizado


Write what the data proved to `./brand/learnings.md` (append-only: read it first, then append at the bottom of the right section: `## What Works`, `## What Doesn't Work`, `## Audience Insights`). Entry format per `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/brand-memory.md`:

```markdown
- [YYYY-MM-DD] [email-sequences] subject-pattern=question outperformed curiosity 2.3x (n=4 sends, source: kit-api)
- [YYYY-MM-DD] [paid-ads] hook=contrarian beat proof ~2.1x on CPA, video only (n=214 clicks, source: meta-csv spring-launch)
- [YYYY-MM-DD] [seo-content] comparison-format pages earn AI referrals; how-to pages don't (n=6 pages, source: ga4-api)
```

**The phrasing rule:** a prior is an instruction a generator can apply verbatim. "Question subjects beat curiosity subjects for this list" tells a generator writing subject lines exactly what to do. "Email engagement was strong this month" is not a prior; it dies in the report.

**The bar for writing an entry** (below it, the finding stays in the report as an observation):

- An effect of ~2x or more with at least ~20 events per arm of the rarer metric, **or**
- The same direction across 3+ independent instances (sends, posts, weeks), **or**
- A refuted prediction, even directional. These always get recorded, marked `(directional)`.

Never write a prior from model knowledge or from a single ambiguous send, and never write "channel X works" from platform conversions alone (2e). An empty review writes zero entries and says so in one line.

Draft learnings other skills left under "Draft learnings" in a matched campaign's `notes.md` are candidates: they enter `learnings.md` only if they clear this bar. The entries themselves live in `learnings.md`; the report does not paste them, and Files saved shows the count.

**Compaction protocol.** This skill is the one that runs it. When learnings.md exceeds ~50 entries: promote durable, repeatedly-confirmed findings to a `## PRIORS` section at the top (one line each, with confirming dates); merge near-duplicates into the strongest entry (largest n, most recent); archive stale or superseded entries to `./brand/.history/learnings.<YYYY-MM-DD>.md`, moved and never deleted. Note the compaction in the Files saved line for `learnings.md`.

**Winners become gold cases.** When one asset clearly beat its siblings by the same bar (a subject line, an ad, a page variant), save it as a gold case at `./brand/gold/<skill that made it>/<YYYY-MM-DD>-<slug>.md` per `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`, with "What shipped" holding the winner and "Why" holding the result and its n instead of a quote. The next run of that skill reads it as the bar. The pattern itself goes to `learnings.md` as above, never to `checks.md`: checks come from the user's edits, priors come from data.

**Bookkeeping in the artifacts reviewed** (campaign files, not brand memory): write each ad cell's numbers into its `results` block in `ad-matrix.json` (spend, impressions, clicks, conversions, notes; schema: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/schemas/ad-matrix.schema.json`), and flip `assets.md` statuses the data proves (`draft`→`live` for anything with traffic, `live`→`retired` for anything killed).

---

## Phase 4: RECOMMEND

3-5 next actions, ranked by **expected impact = size of the leak × confidence in the data × cheapness of the fix**. A medium win you're sure of outranks a big win read from 30 clicks. Each action names its evidence and its concrete skill invocation. The recommendation is finished when the user can run it without thinking:

- "12 queries sitting at position 8-15 with real impressions, mapped to 3 pages → `/boring-marketing-seo-content` refresh on those 3 (striking distance: the cheapest clicks in SEO)."
- "The proof-hook video beat the other ads on CPA ~2.1x → `/boring-marketing-paid-ads` round 2 scaling that hook into fresh creative before fatigue."
- "Lead magnet page converts ~1.9% vs ~4.1% sitewide. That is a magnet-offer mismatch, not a traffic problem → `/boring-marketing-lead-magnet` with the VoC objections that surfaced."
- "AI referrals are ~3% of sessions but convert ~2x organic → `/boring-marketing-ai-search` to find which queries cite you and widen the footprint."

- "Performance Max is credited with most conversions, but answered calls per day didn't move when its budget was cut last month → `/boring-marketing-ads-incrementality-check` with a planned 4-week pause before renewing it."

(Rates and counts above are illustrative.)

The #1 recommendation must address the Phase 2d bottleneck. The rest are opportunistic wins from the same data. Anything the data can't support yet becomes a measurement recommendation instead ("variant B never got enough sends to call, so rerun the test before changing anything").

---

## Mode: MONTHLY (routine-safe, non-interactive)

Called by the shipped monthly-review routine. **Zero questions, ever.** Every decision has a default.

1. **Pull:** every source with keys present (Phase 1c), prior calendar month + the month before for comparison. No keys at all → write a short report to `./campaigns/performance/<YYYY-MM>.md` naming exactly which keys to set or which exports to paste next time, and stop. Partial coverage is fine; state it.
2. **Diagnose:** Phases 1d-2d unchanged. Additionally diff against last month's report if `./campaigns/performance/` has one: metric deltas, last month's recommendations and whether anything in `assets.md` shows they were acted on (acted-on vs ignored is itself reported, without nagging).
3. **Learn:** Phase 3 unchanged. Entries only above the bar, compaction check included.
4. **Write** `./campaigns/performance/<YYYY-MM>.md`:

```markdown
## PERFORMANCE REVIEW: <Month YYYY>
<date> · the monthly read, vs <prior month>

### The bottleneck
<one paragraph: the stage, the math, the classification>

### Recommended actions
<ranked, each with evidence + /skill invocation>

### Channel notes
<per channel with data: the 2-3 metrics that matter, direction vs last month>

### Predicted vs actual
<refuted first, then confirmed, one line each; the untestable ones in one line>

### Sources and assumptions
<10 lines at most: what was pulled and what was skipped for lack of a key, in plain
words; the data quality; what to confirm; a learning that changed the read, only if one did>
```

5. Append one `assets.md` row for the report. A thin month produces a short report. Never pad.

---

## Output

REVIEW mode follows the four-section contract (`${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/output-format.md`): deliverable header (`## PERFORMANCE REVIEW: <scope>` plus one line of date and what the review is for); content (bottleneck first, then recommended actions, channel notes, predicted vs actual, and one Sources and assumptions note that names every source in plain words, such as "Search Console pulled live Nov 13, Meta export pasted, one screenshot, the lowest fidelity"); **Files saved**; **What's next**. Length: about 1,200 to 2,500 words in the file, shorter for a thin month. Chat carries the bottleneck, the actions and the note, with the full tables in the file. No normalized rows, script paths or pull commands in either.

| Mode | Writes |
|---|---|
| REVIEW | `./campaigns/performance/<YYYY-MM-DD>-review.md`, `learnings.md` (appended), `ad-matrix.json` results + `assets.md` statuses where matched |
| MONTHLY | `./campaigns/performance/<YYYY-MM>.md`, `learnings.md` (appended), same bookkeeping, `assets.md` report row |

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.

## What's next

Routing here is dynamic: the Phase 4 recommendations ARE the routing. Defaults when nothing dominates (and add the monthly-review routine from `automations/routines/monthly-performance-review.md` so MONTHLY runs without you, ~5 min):

- Run the #1 recommendation's skill, which carries the evidence with it (~15-30 min)
- `/boring-marketing-positioning-angles`: if the diagnosis was an offer problem, the angle is the fix, not the copy (~15 min)
- `/boring-marketing-ads-incrementality-check`: if one channel claims most of the results and no natural experiment exists, plan a pause test against the phone log or order system (~20 min to plan)
- `/boring-marketing-competitive-intel` watch: if performance dropped with no internal cause, check whether the category moved (~10 min)
