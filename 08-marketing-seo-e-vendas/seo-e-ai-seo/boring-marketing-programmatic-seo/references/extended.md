# Conteúdo modularizado

**Quality gate, template level.** After generating, silently sample 5 random pages
(random, not the 5 best rows) and score each against the uniqueness bar. The per-page
results go in `./campaigns/pseo-<slug>/notes.md`; the client sees only the passing library:
- Page-7-vs-page-3 test passes (distinct facts a reader couldn't get elsewhere in the set)
- ≥3 row-unique facts visibly rendered, boilerplate ≤50%
- Answer-first block actually answers, names the entity, uses row data
- Title frame varies across the sample; FAQ questions are entity-real
- Internal links resolve and the related-spokes choice makes sense

If ANY sampled page fails, the fix is the **template or the dataset, not that page**:
hand-patching one sampled page leaves the same defect on the 295 you didn't sample.
Fix, regenerate, resample. About 3 rounds is the practical ceiling; past that the dataset
is too thin, so go back to Phase 2 or cut scope, and say so in one line in the note.

**Ramp / publish guidance.** Publish in batches of 20-50 pages. Start with the hub plus
the strongest-data batch. Before releasing the next batch: check GSC (or
`site:domain.com/<hub>/` as a weak proxy) for indexing of the prior batch. Most of it
indexed and impressions appearing means proceed; widespread "Crawled - currently not
indexed" means stop and improve quality before adding volume, because that status at
scale is Google telling you the pages aren't clearing the value bar. Update the
sitemap per batch; ping IndexNow if the stack supports it (reaches Bing and Copilot;
ChatGPT uses its own index, so keep its crawlers allowed in robots.txt).

## Phase 5: Measure

Write the measurement plan into `validation.md` at ship time; execution belongs to
/boring-marketing-performance-review on a monthly cadence.

- **GSC pattern check:** filter pages by the hub path prefix. Track indexed count,
  impressions, clicks, and average position per batch. Healthy PSEO shows a long-tail
  curve (many pages with modest impressions), not five pages carrying everything.
- **Cull-or-improve rule:** any page with 0 impressions after 60 days indexed gets one
  of three treatments: enrich (add real data), consolidate (merge into a sibling or
  the hub with a redirect), or remove (410/redirect). Never leave it: index bloat drags
  the whole domain's quality signals, so dead pages tax the pages that work.
- **LLM citation spot-check:** quarterly, run 5-10 "best <x> for <modifier>" prompts
  against AI surfaces and record whether the library's pages get cited. This is the
  channel classic rank trackers miss and often where PSEO pays first.
- **Refresh trigger:** `last_verified` in the dataset is the clock. Stale rows (per the
  data's natural decay: pricing quarterly, census yearly) get re-enriched and pages
  regenerated; `dateModified` must reflect real content changes only.

## Output

Per the four-section contract (`start-here/references/output-format.md`):

1. Header: `## PSEO LIBRARY: <pattern>` plus one line of date and what the library is
   for. The verdict goes in the content, not the header.
2. Content: verdict and why, dataset stats in one line (rows kept and dropped),
   template decisions, the batch plan, then the Sources and assumptions note (10 lines
   at most, gap-aware receipt at most 3 of them). No sample scores, data tags or tool
   names. `validation.md` runs about 1,200 to 2,500 words; the dataset, template and
   pages are their own files.
3. **Files saved:**
   - `./campaigns/pseo-<slug>/validation.md`
   - `./campaigns/pseo-<slug>/dataset.csv`
   - `./campaigns/pseo-<slug>/template.md`
   - `./campaigns/pseo-<slug>/notes.md` (sampled-page checks, evidence packs)
   - generated pages (repo paths or `./campaigns/pseo-<slug>/pages/`)
   - `./brand/assets.md` (1 entry appended)
4. What's next (below).

A NO verdict still ships `validation.md`; a documented kill is a deliverable.

**What's next:**
- /boring-marketing-seo-content: write the hub pillar to editorial depth, or the 3-5 pages a NO verdict
  recommends (~30 min)
- /boring-marketing-performance-review: schedule the monthly GSC pattern check + 60-day cull pass
  (~10 min)
- /boring-marketing-keyword-research: mine the next pseo-shaped cluster once batch 1 is indexing
  (~20 min)
- /boring-marketing-ai-search: share-of-model audit for the modifier queries this library targets
  (~15 min)

Or tell me what you're working on and I'll route you.

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.
