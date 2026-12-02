# Conteúdo modularizado

other two concepts and the build rules.

**Agencies serving local businesses** have a strong magnet of their own, a free
automated report on the owner's website. The worked example in `references/report-zap.md`
is a four-step Zap (new form entry or sheet row, read the prospect's site, AI writes a
short report as HTML, email it), with the prompt and the lessons from building one.

## Phase 4. BUILD MODE

The user picked. Build the thing itself, not a spec or notes for a quiz tool. Confirm the
selection in one line, gather only the inputs the build requires (offer details, pricing,
real numbers for formulas, audit criteria; never invent these), then produce.

### Interactive formats: quiz, calculator, instant quote, AI audit

Load `references/interactive-build.md` and follow it. The deliverable is a **working
app**: single-file HTML by default (or a Next.js component if the user has a project to
put it in), with real scoring or pricing logic, 3-5 reachable result profiles where
relevant, the capture gate, and the ESP or webhook stub with the key location commented.
For local calculators, the capture asks for phone and zip and the zip is checked against
the service area. The spec's pre-ship QA is mandatory: open it, click every path, check
the math against a hand-worked case. An interactive magnet that errors on the first click
converts worse than no magnet.

Files: `./campaigns/{name}/app/` (the app and a README) plus
`./campaigns/{name}/lead-magnet.md` documenting the questions, formulas, price sources and
profiles, and the bridge logic, so /boring-marketing-email-sequences and /boring-marketing-direct-response-copy can read the
magnet without parsing JavaScript.

### Automated report magnets

When the magnet is "your site or data in, a report out by email", load
`references/report-zap.md`. Build the prompt and the step-by-step setup, run it once on a
real input before handing it over, and save the prompt as `./campaigns/{name}/prompt.md`.

### AI-era formats: prompt packs, skill packs, workflow bundles, agents, datasets

Load `references/ai-era-magnets.md` for the bridge logic, then build the actual artifact:
the tested prompts with use notes, the SKILL.md and references of a skill pack, the
workflow JSON and setup README, or the agent's full system prompt and gate page.
Everything executable gets the same bar as interactive formats: test it before shipping.

### Written formats: checklist, template, guide, swipe file, challenge

- **Checklist:** 10-25 items grouped by phase; each is an action, why it matters, and a
  gotcha; a quick-start top 3; a bridge section and CTA at the end. For a seasonal local
  checklist, split it into "you can do this" and "call a pro".
- **Template:** instructions, [BRACKETED] fill-ins, guidance per section, one fully filled
  example, the bridge.
- **Guide:** a TL;DR up top; 3-7 sections, each principle, why, how, example; a "put it
  together" section; the bridge. 1,500-3,000 words.
- **Swipe file:** 20-50 items by category, each with its source and why it works. The
  annotation is the defensibility, so it can't be thin.
- **Challenge:** day by day, each with a 15-30 minute action, a teaching point, a success
  metric, an engagement prompt and a subject line; the final day bridges. The emails
  themselves belong to /boring-marketing-email-sequences.

Every written magnet passes the Phase 3 defensibility test as built: if the draft reads
like something an AI assistant would produce from the title alone, it isn't done. Add the
user's data, examples, opinions and numbers until it couldn't have come from anyone else.

### Quality gate

Before presenting, check the magnet against its own promises, silently: the quick win is achievable
in the stated time; the bridge reads as a natural next step, not a pitch; the voice matches
`voice-profile#tone-spectrum` (read result-profile and bridge copy against it); interactive
apps passed the QA walk; no fabricated statistics anywhere, and every number is the
user's real number or clearly marked illustrative. Fix what fails, then present only the
passing magnet. If learnings.md holds a prior (a hook or format that performed) that
changed the build, give it one line in the note; otherwise say nothing about it.

## Output

Files first, chat second.

```
./campaigns/{magnet-name}/
  lead-magnet.md     ← full content, or the documented logic for app formats
  app/               ← interactive formats only: index.html (or component + API route), README.md
  prompt.md          ← automated report magnets only: the full prompt and the Zap steps
  brief.md           ← goal, format, hook, audience, bridge, paid offer,
                       differentiation vs researched competitors, distribution plan
  notes.md           ← working file: competitor evidence packs, ad hooks, URLs, QA results
```

Magnet name: lowercase-kebab from the concept ("The Dallas Water Heater Price Check" →
`water-heater-price-check`). `lead-magnet.md` carries frontmatter: title, format, hook,
bridge_to, target_audience, consumption time, status, date. Append one line per asset to
`./brand/assets.md`.

Chat delivery per `start-here/references/output-format.md`: `## LEAD MAGNET: {name}` plus
one line of date and what it is for, a content summary (what's in it, the bridge in one
line, and for apps how to deploy and where the ESP key goes), one short **Sources and
assumptions** note (10 lines max, including any real numbers the owner still has to
supply), **Files saved**, **What's next**. The QA walk stays in `notes.md`.

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.

## What's next

- `/boring-marketing-landing-page` for the opt-in page, built on this magnet's hook and bridge (~20 min)
- `/boring-marketing-email-sequences` for delivery and follow-up; for quizzes and audits, per-segment
  sequences keyed to the result profiles; for local, the quote follow-up (~15 min)
- `/boring-marketing-speed-to-lead` for local magnets, so every price check or quote request gets a fast
  call or text (~15 min)
- `/boring-marketing-content-atomizer` or `/boring-marketing-paid-ads` to drive people to it, using the magnet's hook
  (~15 min)
