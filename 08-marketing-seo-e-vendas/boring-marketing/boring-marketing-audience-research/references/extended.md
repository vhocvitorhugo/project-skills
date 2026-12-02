# Conteúdo modularizado

```markdown
# Audience: <brand>
Data: LIVE (...) · Updated: YYYY-MM-DD

## Segments            (per segment: who they are, JTBD, awareness level + the quote that proves it)
## Pain Language       (top pains ranked by frequency × intensity, table-stakes flagged, citing VOC-P IDs)
## Desires & Buying Triggers
## Objections          (and what evidence would dissolve each)
## Watering Holes      (where they actually talk: the live sources from Phase 1, with which segment lives where)
## Dominant Emotion & Sophistication
## Surprises           (findings that contradict current positioning/assumptions)
```

The `## Pain Language` heading is load-bearing. Other skills read
`audience#pain-language` by anchor.

Then deliver in chat per the output contract: `## AUDIENCE RESEARCH: {Brand}` with one line
of date and what the research is for (no data label); **the 5 most actionable findings** on
one screen (lead pain + its phrase, dominant emotion, sharpest switching trigger, the
headline-ready vocabulary, the biggest surprise), each with one verbatim quote and where it
was said ("Google review, Mar 2026"), never a VOC ID; one **Sources and assumptions** note
in plain words (how many quotes from how many sources, read live on what date; any source
skipped or budget-capped; segment claims that are provisional; what to confirm); **Files
saved** with paths and (new)/(updated) markers; **What's next**.

## Refresh mode

When audience.md/voc.md exist and the user says refresh:

1. Read both files; note `Mined:` date and the sources used.
2. Re-run Phase 2 with a smaller fan-out (3-4 subagents) against the same watering holes
   plus any new competitor, instructing miners to prioritize content **newer than the
   last mine date**.
3. Diff, don't rewrite: classify findings as **NEW** (theme absent from existing files),
   **SHIFTED** (frequency/intensity moved, language changed), or **CONFIRMED** (still
   true, one line, no re-litigation).
4. Append new quotes to voc.md with fresh IDs (never renumber existing ones; downstream
   files cite them); update audience.md sections only where something shifted; version
   the old copies to `.history/` as usual.
5. Chat output leads with NEW and SHIFTED only.

## Interview fallback

No URL, no web access, or the user wants a draft now. Deliver a draft first, questions
last: write `./brand/audience.md` from what you know of the category, labeled `Data:
MODEL KNOWLEDGE (not yet checked against real customers; verify before spending)`, in
the same structure as a Full run so a later run upgrades it in place. Every segment and
pain in it is a hypothesis. End the file and the chat reply with these questions; the
answers turn the draft into evidence:

1. Who buys this, and what's their job title or life situation?
2. What were they doing about the problem before finding you?
3. What's the last thing 2-3 real customers said to you, as close to word-for-word as you
   can get?
4. Why do the people who *don't* buy say no?
5. Where did your best customers say they heard about you or hang out online?
6. What's the one belief about your market you'd bet money on that you've never verified?

voc.md holds only real words: write it from answers to Q3, marked `source: founder-recall`;
never invent quotes. If the web was the blocker, say in one line that allowing WebSearch
and WebFetch (`/permissions`) and re-running upgrades the draft to mined research.

## Output

Per `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/output-format.md`: HEADER / CONTENT / FILES SAVED / WHAT'S NEXT. Files
first, chat second. Append one line per file to `./brand/assets.md`. One optional
one-line ask at most ("If a finding turns out wrong in market, tell
/boring-marketing-performance-review"). No feedback interview.

**What's next** (pick 2-4 that fit the situation):

- `/boring-marketing-positioning-angles`: the VoC white space + switching triggers feed angle generation
  directly (~15 min)
- `/boring-marketing-direct-response-copy`: voc.md Vocabulary section is the headline bank; copy can now
  quote, not invent (~15 min)
- `/boring-marketing-lead-magnet`: the top problem-aware pain usually names the magnet (~10 min)
- `/boring-marketing-brand-voice`: if vocabulary mining showed the brand speaks industry while customers
  speak plain (~10 min)

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.
