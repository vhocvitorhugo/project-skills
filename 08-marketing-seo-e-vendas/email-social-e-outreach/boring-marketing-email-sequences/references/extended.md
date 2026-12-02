# Conteúdo modularizado


With a real domain, audit it (the domain in the From address):

```
bash ${CLAUDE_SKILL_DIR}/scripts/deliverability_check.sh <domain> [dkim_selector ...]
```

Load `references/deliverability-2026.md` to read the results and write fixes; current
requirements and thresholds live there. Compliance means SPF and DKIM passing with a
DMARC-aligned From domain, DMARC published (p=none at minimum), one-click unsubscribe
honored within 2 days, complaints under the enforced thresholds, and no bulk sending from
@gmail.com.

Show findings, never the command. Output a **pass/fix list**: each FAIL with the exact DNS record or ESP setting to change
(templates in the reference), each WARN with a one-line judgment. The script can't see
unsubscribe headers or complaint rates; list those as verify-in-ESP items. With FAILs, say
plainly: fix before sending, or the sequence gets throttled however good the copy is. The
user may ship anyway; the preflight result goes in `brief.md` either way. For a brand-new
domain, schedule the warm-up ramp (reference file) into the send plan.

## Phase 3. Write the sequence

Every email does ONE job (its framework slot), drives ONE CTA, and reads like the brand:
apply `voice-profile.md` register and rhythm, and quote `voc.md` in pain and objection
moments. Short paragraphs; email is scanned. Real numbers from the user's business only;
mark illustrative numbers ("say 2.1%"). Never fabricate testimonials, case studies or
results; without a proof asset, write the proof email around a demonstration of the method
or a named, checkable fact. Open loops between emails ("Thursday: the part nobody budgets
for") keep momentum, and the P.S. is a real slot for a second angle on the CTA.

### Subject lines

Three variants per email is the default, and the craft has moved:

- **Specificity beats curiosity tricks.** The old playbook ("." as a subject, "quick
  question", fake "re:") is spam-filter bait and readers have seen it ten thousand times.
  Curiosity still works when anchored to a concrete stake ("The $40 grinder mistake").
- **Write for the AI inbox layer.** Gmail and Apple summarize emails and rewrite previews.
  Subject, preview and the first ~80 words are one unit a machine may paraphrase, so
  front-load the concrete value. A story cold-open that buries the point summarizes as
  "a personal anecdote"; it belongs in CONNECT emails only.
- **The three variants:** A, direct and specific (the default pick); B, an angle shift
  (question, contrarian or stake-first; same substance, different door); C, personal
  register (lowercase, conversational, for voices that support it). Each takes a genuinely
  different approach.
- Under about 50 characters; the preview complements, never repeats; no ALL CAPS, no
  punctuation pileups, emoji only if the voice profile uses them.

### Testing: clicks decide

Recommend one A/B test per sequence (usually email 1 or the first pitch) and name the
winner metric: **clicks, replies or conversions, never opens**. Below about 1,000
recipients per arm, subject-line tests are coin flips; for small lists (and most local
businesses), compare sequence-level results across months instead (quotes closed, reviews
received, tune-ups booked). When the user reports results, append them to learnings in the
standard format (the explicit-user-feedback exception to /boring-marketing-performance-review's ownership).

## Phase 4. Quality gate

Before writing files, check: one job per email, one CTA per email, voice match, no purged
subject patterns, bridge logic explicit by the SOFT PITCH email, objections from voc.md
actually answered, no fabricated numbers or invented social proof, pitch timing matches
the diagnostic. For local sequences also: a stop rule on every step, a named sender, texts
under 300 characters, and real scarcity only. Rewrite the failing emails; about three
passes is the ceiling, past which the offer or proof is the constraint, so say what's
still weak. A sequence that reads "content, content, BUY NOW BUY NOW" failed regardless of
line-level quality. Cold outbound also needs: every email under 80 words, a signal or
the no-signal opener, a footer with a mailing address and an opt-out, and the stop rules
in the send plan. Coverage check for every type: each reasonable reading of the request
is covered, and the revenue lever comes first. Run this gate privately; it never appears
in the deliverable.

## Output

Files first, then chat (per `start-here/references/output-format.md`).

```
./campaigns/<sequence-name>/
  brief.md                  goal, type, segment, bridge logic, preflight result
                            (or "not run, no sending domain yet"), ESP status, timeline
  sequence-summary.json     conforms to start-here/references/schemas/email-sequence-summary.schema.json
  emails/
    01-delivery.md          {nn}-{purpose}.md, zero-padded, purpose in kebab-case
    02-connection.md        (welcome: delivery, connection, quick-win, value-story, bridge,
    ...                      soft-pitch, direct-pitch · conversion: open, desire, proof,
                             objection, urgency, close · local: quote-sent, quote-check,
                             quote-objection, quote-ask, quote-close, review-text, ...)
  texts/                    local sequences only: {nn}-{purpose}.md, same frontmatter
```

Each email file: frontmatter (`email`, `sequence`, `purpose`, `send_day`, `send_time`,
`subject_line_a/b/c`, `recommended_subject`, `preview_text`, `cta`, `status: draft`; texts
use `channel: sms` and skip the subject fields), then the three subject variants with
one-line rationales and the recommended test, then the copy.

`sequence-summary.json`: the schema's `sequence_type` enum maps conversion to `"sales"`
and the local follow-ups to `"custom"`; `esp_compatibility` uses the legacy `"convertkit"`
token for Kit; recommended subject first in `subject_lines[]`. Text steps go in `emails[]`
with a `purpose` starting `sms-` and the text's opening line as its one subject entry.
Skip `performance_targets` unless the grounding pull produced real baselines.

Chat summary: a sequence map (email, day, recommended subject, job, CTA), one line per
other reading covered, the preflight pass/fix list only when a real domain was checked
(otherwise the one-line DNS reminder), applied priors, a one-line note on what the copy
rests on, files saved, what's next. No script paths, scores or gate checklists. Append one line per asset to
`./brand/assets.md`. At most one follow-up ask: "When this has send data, tell
/boring-marketing-performance-review which subject won."

## Phase 5. ESP push (only with keys, only with consent)

Load `references/esp-apis.md`. Every push creates DRAFTS or inactive sequences only, never
activates or sends anything, and the skill confirms with the user before any push.

- **Kit:** builds the whole sequence via API: the sequence shell (`active: false`), then
  one `POST /v4/sequences/{id}/emails` per email with subject, preview, HTML and
  `delay_value`/`delay_unit`, all `published: false`. The user reviews and flips it live.
- **Beehiiv:** automation flows are built in the UI. Create one-off posts as drafts
  (Enterprise-gated); never enroll subscribers or trigger a flow.
- **Resend:** a sequence is one Automation with delay steps between emails, created
  disabled for the user to enable (it needs saved Templates and an app that emits the
  trigger event). Without that, one draft broadcast per email with timing as a file
  handoff. Details in `references/esp-apis.md`.
- **Loops, Mailchimp, HubSpot, and field-service or texting tools:** detection and stats
  only where supported; file handoff for content.

**The gate, always:** show the exact API calls and payloads, get an explicit "yes, create",
create drafts or inactive sequences only, and report back the created IDs or URLs.

## Worked examples (all numbers illustrative)

**Creator: "Espresso Dial-In Cheat Sheet" (free PDF) leading to a $89 video course.**
Home-coffee hobbyists, problem-aware, an impulse-leaning price but an unproven offer, so 7
standard.

| # | Day | Recommended subject | Job | CTA |
|---|---|---|---|---|
| 1 | 0 | Your dial-in cheat sheet (+ the 10-second first fix) | DELIVER | Download, reply with your setup |
| 2 | 2 | I wasted a kilo of beans learning this | CONNECT | Read the story |
| 3 | 4 | The grind-size mistake that makes espresso sour | VALUE | Try the 2-step fix |
| 4 | 6 | Why your milk drinks taste flat (it's not the milk) | VALUE | Try the texturing drill |
| 5 | 8 | The cheat sheet fixes shots. It can't build technique | BRIDGE | See what the course covers |
| 6 | 10 | Espresso Fundamentals is open (is it for you?) | SOFT PITCH | Course page |
| 7 | 12 | Last note on the course. Yes or no is fine | DIRECT PITCH | Enroll |

Email 3 in full (`emails/03-quick-win.md`, frontmatter as above with send_day 4):

```
If your espresso tastes sour, the fix is usually 30 seconds away.

Sour means under-extracted, and most of the time that's grind size, not your beans or
your machine.

1. Grind two steps finer. Pull one shot. Taste.
2. Still sour? One step finer again. The shot should slow down noticeably.

You're not chasing a number, you're chasing the moment the sourness drops away.

Thursday: why flat cappuccinos are a texturing problem, not a milk problem.

<sender name>

P.S. Stuck after step 2? Reply with your grinder model. I read every reply.
```

The subject names a specific, checkable thing, the first 80 words carry the value, there's
one CTA, the open loop sets up email 4, and the P.S. earns replies, the best
deliverability signal there is.

**SaaS: a 14-day trial of an invoicing tool.** High-intent trigger, so a fast track
keyed to product actions: day 0 "Send your first invoice in 4 minutes" (activation), day 1
"Turn on reminders for the one client who always pays late" (the aha moment), day 4 a
case walk-through of days-to-paid before and after (proof), day 10 "Your trial ends
Friday: here's what stays free" (honest deadline), day 13 the direct pitch. Skip any email
whose action the user already took.

**Local service: Hartline Plumbing, Dallas TX (a sample business).** A quote follow-up for
water heater replacements: the quote by email and text, a day-1 text from the tech who
quoted, a day-3 email laying out the options and financing, a day-7 call and text holding
the slot until a date, and a day-14 "should I close this out?" The full copy is in
`references/local-templates.md`.

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.

## What's next

- `/boring-marketing-lead-magnet` if the opt-in asset doesn't exist yet (~15 min)
- `/boring-marketing-direct-response-copy` for the page the pitch emails point to (~20 min)
- For a local business, `/boring-marketing-reviews` and `/boring-marketing-speed-to-lead` for the systems these sequences
  plug into (~15 min each)
- `/boring-marketing-performance-review` after the first cohort, to feed results back into learnings
