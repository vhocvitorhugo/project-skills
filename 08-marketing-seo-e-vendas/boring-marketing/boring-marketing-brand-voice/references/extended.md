# Conteúdo modularizado


**Step 1. Generate three samples** using only the profile you just wrote:

1. **Email opening:** 3-4 sentences, as if to their list. Greeting style, rhythm,
   vocabulary, personality all live.
2. **Social post:** for whichever platform the brand is most active on, using that
   platform's row from the adaptations table.
3. **Landing page hero:** headline + subhead + 1-2 supporting sentences. The voice
   under direct-response pressure.

The samples must be genuinely written in the profile's voice. If they could have been
written without the profile, the profile failed before the user even reacts. Run that check
silently and fix the profile first; show only the samples that pass.

**Step 2. Present and ask:** "Does this sound like you? (1) Nails it: save. (2) Close:
tell me what's off. (3) Not right: show me what's wrong."

**Step 3. Process the reaction:**
- **Nails it** → save (Output section below).
- **Close** → ask what specifically feels off: tone, vocabulary, rhythm, or something
  else. Adjust ONLY the implicated profile sections, regenerate all three samples,
  present again.
- **Not right** → ask for an example of something they've written that DOES sound right,
  or a specific description of the miss (too formal? too safe? trying too hard?). If
  they provide an example, run a focused extraction on it and rebuild the offending
  sections. Regenerate all three, present again.

**Step 4. Iteration limit:** after 3 rounds without confirmation, stop spiraling: offer
to (a) save the current best (the profile improves with real use, and any skill that
uses it will surface misses), (b) one more targeted round, or (c) switch modes (usually
Build → Extract on a real example they trust). Present the option honestly; round 4+ of
guessing rarely converges.

---

## The voice profile (canonical format)

Saved to `./brand/voice-profile.md`. Markdown is the single source of truth. No JSON
block. Every claim cites exhibits per `references/voice-extraction-judgment.md`. The Evidence
line, exhibit IDs and appendix live in the file, not in chat. **Load
`references/ai-tells.md` before writing the AVOID section. It is mandatory in every
profile.**

```markdown
# {Brand} Voice Profile
Last updated: {YYYY-MM-DD} by /boring-marketing-brand-voice · Mode: {mode} · Evidence: {LIVE (n sources) | INTAKE}

## Voice Summary
{2-3 sentences. What this voice feels like to encounter, and the one move that makes it recognizable.}

## Core Personality Traits
- **{Trait as observable behavior}:** {what it does in the prose} ({exhibit IDs})
{3-4 traits. Each must survive the competitor-paste test.}

## Tone Spectrum
| Dimension | Position | Mechanism + evidence |
|---|---|---|
| Formal ↔ Casual | {position} | {how it shows up} ({E-ids}) |
| Serious ↔ Playful | {position} | ... |
| Reserved ↔ Bold | {position} | ... |
| Simple ↔ Sophisticated | {position} | ... |
| Warm ↔ Direct | {position} | ... |

## Vocabulary
**Use:** {signature words/phrases, each with when-to-use} ({E-ids})
**Jargon:** {level + what jargon signals for this brand} · **Profanity:** {policy}

## AVOID  ← mandatory
**Brand-specific bans:** {words/phrases this brand never uses, with why} ({E-ids or intake})
**AI tells:** {the 10-20 entries from references/ai-tells.md most likely to contaminate THIS
brand's content, listed explicitly, plus: "no uniform paragraph rhythm, no rule-of-three
runs, no em-dash chains" or whichever structural tells apply}

## Rhythm & Structure
**Sentences:** {the mix, not the average} ({E-ids})
**Paragraphs / Openings / Closings / Formatting:** {observed habits} ({E-ids})

## POV & Address
First person: {I/we/mix} · Reader: {how addressed} · Stance: {peer/guide/rebel/insider} ({E-ids})

## Platform Adaptations
| Platform | Tone shift | Structure & length notes |
|---|---|---|
| X | | |
| LinkedIn | | |
| Instagram | | |
| TikTok | | |
| YouTube | | |
| Threads | | |
| Reddit | | |
| Email | | |

## Example Phrases
**On-brand:** {2-3, drawn from or modeled on exhibits}
**Off-brand:** {2-3, each with why it's wrong}

## Evidence Appendix
| ID | Quote (verbatim) | Source |
| E1 | "..." | {URL or "intake"} |
{...all exhibits cited above}
```

### Filling the adaptations table: judgment, not template defaults

All 8 rows are required (downstream skills, content-atomizer especially, read this
table per platform). Think each row individually; a casual brand may be MORE buttoned-up
on LinkedIn while a formal brand loosens on X. Channel-specific judgment:

- **X:** the punchiest, most opinionated version of the voice; long-form posts are
  standard, so define both the one-liner register and the essay register.
- **LinkedIn:** substance-forward; the voice survives but leads with the insight, not
  the personality.
- **Instagram:** caption voice. The personality compressed; visual carries the rest.
- **TikTok / YouTube:** SPOKEN voice: write for the ear, contractions and fragments
  natural, the hook register in the first seconds matters more than anywhere else. If
  spoken exhibits exist, this row leans on them.
- **Threads:** conversational, lower-stakes than X. The voice off-duty.
- **Reddit:** the voice nearly disappears; community-first, zero marketing scent, plain
  first-person. A brand that sounds like a brand on Reddit gets buried. Say so in the
  row.
- **Email:** warmest, most 1:1 register; the reader gave you their address, write like
  it.

---

## Worked example (excerpt, neutral)

Extract mode on a fractional-CFO-for-restaurants founder: 2 site pages, 14 LinkedIn
posts, 1 podcast transcript. Excerpted to show the evidence standard. A real profile
completes every section:

```markdown
## Voice Summary
Reads like the line cook who became the numbers guy: kitchen metaphors doing real
analytical work, margins discussed in plates and shifts, allergic to consultant-speak.
Recognizable move: translates every financial concept into a service-window decision.

## Core Personality Traits
- **Kitchen-floor credibility:** anchors abstract finance in physical restaurant work, as in
  "your food cost isn't a spreadsheet problem, it's a walk-in problem" (E3); opens the
  podcast with prep-shift stories, not credentials (E9).
- **Numbers without hedges:** states figures flat with no softeners ("say a 4% swing" style
  illustrations, never "studies suggest") (E5, E12). Zero instances of "I think" in 14 posts.

## Tone Spectrum (excerpt)
| Formal ↔ Casual | Casual in syntax, precise in numbers | Fragments mid-argument (E2),
  but figures always exact, never rounded for effect (E5) |

## AVOID (excerpt)
**Brand-specific:** "hospitality space," "P&L journey," anything that sounds like a
franchise consultant (anti-model named in intake). **AI tells:** seamless, leverage,
unlock, "it's not just X, it's Y," rule-of-three runs, uniform 2-sentence paragraphs.
```

Note what's NOT here: "passionate about helping restaurants," "approachable but
professional". Those lines would survive in any competitor's profile, so they don't
exist in this one.

---

## Output

Per `start-here/references/output-format.md`:

1. `## VOICE PROFILE: {Brand}`, then one line of date and what the profile is for. No mode,
   data label or evidence line.
2. The short form: voice summary, traits, tone positions and the AVOID list, with a verbatim
   quote where it makes a claim concrete. Exhibit IDs, the appendix and the platform table
   stay in the file. For Drift Check, the verdict, worst examples and action. Budget: the
   profile file runs about 1,200 to 2,500 words including exhibits.
3. **Sources and assumptions** (10 lines at most), in plain words: what the profile rests on
   ("6 sources, about 9,000 words, read live on Nov 13" or "built from your answers, no
   published content yet"), what could not be read, what to confirm. A learnings.md prior
   that changed the work gets one line.
4. **Files saved:**
   - `./brand/voice-profile.md` (new or updated; the old version is auto-saved to
     `./brand/.history/`)
   - Drift Check: `./campaigns/voice-drift/{date}-drift-report.md` (new)
   - Update `brand.yaml`; append one line to `./brand/assets.md`
5. **What's next:**
   - `/boring-marketing-positioning-angles`: the voice now has a spine; find the angle it should argue
     (~10 min)
   - `/boring-marketing-audience-research`: if audience.md was missing, the jargon-level calls were
     inferred (~15 min)
   - `/boring-marketing-direct-response-copy` or `/boring-marketing-content-atomizer`: first real use; both read this
     profile (~15 min)

Optional one-line ask after first real use: "When you've shipped content with this
profile, tell me what felt off. One line is enough."

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.
