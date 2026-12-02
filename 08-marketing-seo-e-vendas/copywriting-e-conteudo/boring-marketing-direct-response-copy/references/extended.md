# Conteúdo modularizado

  levers.** Speed ("Water heater replaced today in Dallas. Call by noon."), price clarity
  ("$____ installed. The price we quote is the price you pay."), guarantee ("On time, or
  the trip is free."), proof ("4.9 from 1,200 Dallas homeowners", real count only), and
  service area ("Plumbers for Lake Highlands and Lakewood"). Use a lever only when the
  business already delivers it; the claim gate applies. Price clarity is the lever
  most often missing. In a Housecall Pro survey of 1,040 US homeowners (Oct 2025, vendor
  data), 97% said transparent pricing matters when hiring a pro and 77% named hidden or
  surprise costs as a top frustration.
- **The first screen on a phone carries the argument:** service and area, the promise,
  proof, and tap-to-call with the number visible. "Licensed, insured, family owned" sits
  under it as small text, never as the headline.
- **Job type sets the length.** Emergency copy is short (nothing to read before the
  number); urgent jobs need the price, the arrival window and reviews; planned projects
  need the method, proof of similar jobs, warranty, financing and an FAQ.
- **The CTA is usually the call,** with text as a second option for people at work.
- **Testimonials carry first name, last initial and neighborhood,** and name the before,
  the time and whether the price matched the quote.

## Phase 3. Variants

Generate variants by default (a tight single-asset ask can skip them; say so).

**Headlines: 5-10**, spanning frameworks (direct benefit, curiosity, proof, contrarian,
story, customer quote; for local, the five levers) plus hybrids. Numbered, the pick
starred, led by a Quick Pick:

```
QUICK PICK
★ "{headline}"
  → Best for: {who's reading and where they came from, in plain words}
  → Why: {one sentence}
See all {N} variants below.
```

Every variant passes the claim gate; a variant that only works with an unbuilt feature
belongs on the To make this true list, not in the set.

**Body: 2-3 variants** for pages. A, the control (the straight version of the angle). B,
contrarian or risk-reversal lead (best for skeptical readers and saturated markets). C,
proof-led (strongest evidence first; best for product-aware readers and planned
purchases). One note after each: angle, best for, recommended test.

**Email subject lines: 5-7** (direct benefit, curiosity, story teaser, question,
contrarian). Star the pick. **Ads:** one set per hook, with the landing page headline it
must match noted beside each.

## Phase 4. The gate

**The claim check runs first and is pass or fail.** Put the fact sheet beside the copy.
Every claim in the headline, subhead, body, offer, guarantee and CTA line traces to a
fact. One unsourced claim fails the gate whatever the score: cut it or move it to To make
this true.

**Load `references/calibration-anchors.md` before scoring.** Scores without anchors drift
toward flattery. Score the recommended variant 1-10 on seven dimensions:

| Dimension | Question |
|---|---|
| Clarity | Does a distracted reader get the core message in one pass? |
| Specificity | Real numbers, named details, concrete mechanisms? |
| Voice | One identifiable human, or a committee? |
| Desire | Is the after-state a moment they can picture, not an adjective? |
| Proof | Is every claim covered by evidence that exists? |
| Urgency | Is there an honest reason to act now? |
| Flow | Does each line pull to the next, headline to CTA? |

**No proof yet** (a new offer): score Proof `n/a`, keep claims as quiet as the evidence,
and judge the other six against 48/60.

**The loop:** if any dimension is below 7 or the total is below 56/70, rewrite only the
weak dimensions and rescore. About three passes is the ceiling; past that the constraint
is the offer or the proof inventory, so say so in one plain line. Never invent scarcity
to lift Urgency (a quiet cost-of-inaction line scores 6-7, and that's fine), and never
score Proof on evidence the user hasn't provided.

**Scores stay out of the deliverable.** The score table and its history go in `brief.md`
(full runs) and nowhere else. The copy file and the chat summary carry the copy, the To
make this true list and a short evidence note. "Score this" requests are the exception:
there the scorecard is what was asked for.

**Promise-match check (pages, ads and emails that link to pages):** put the source (ad,
email, post) beside the page's first screen. The offer and the promise appear in the same
words. A mismatch fails the gate whatever the score.

## Phase 5. Write for the AI reader too

Buyers ask an assistant "is this legit?" or "how much should this cost?" before buying,
and the assistant reads the page. It keeps facts and drops adjectives, so copy built on
adjectives summarizes to nothing.

- Make every major claim survive paraphrase: specific, verifiable, mechanism attached.
  "Median invoice paid in 9 days (n=1,400 users)" survives; "lightning-fast payments"
  evaporates. Cite a source inline for big claims.
- Write the FAQ for the objections an assistant would surface: real pricing, refund or
  cancellation terms, who it's not for, how it compares to the obvious alternative. For a
  local business: trip fees, how soon, what's guaranteed, the areas served, financing.

## A/B testing

Suggest 2-4 tests. Priority order: headline, offer framing, proof structure, CTA, body.
One variable per test. Under about 1,000 visitors a week, small refinements never reach a
readable result, so test big swings only (a different angle or lead) and say so plainly.
Measure the action that pays (sales, sign-ups, calls and form fills for local), not clicks.
Never project impact numbers; state the hypothesis and the metric.

## From copy to page

Page architecture and the build live in `/boring-marketing-landing-page`. After page copy passes the gate,
offer the handoff and pass forward the copy file path, the awareness level or job type,
the traffic source with its ad text, and the variant list. The copy file is the contract;
the build is diffed against it.

## Output

Files first, summary second, per `start-here/references/output-format.md` (deliverable header, content,
**Files saved:**, **What's next:**). The content is the copy itself, then **To make this
true** (when there is one), then a short evidence note: what the claims rest on (the
brief, the site, n reviews, dated sources) and anything the user should verify before it
goes live. No score tables, framework labels or script paths.

```
./campaigns/{name}/
├── brief.md          # full runs only: angle, awareness level, traffic source and its
│                     # promise, VoC evidence, fact sheet, score history (working file)
└── landing-page.md   # or sales-page.md / emails/{subject-slug}.md /
                      # ads/{platform}-{variant}.md / social/{platform}-{desc}.md
```

Each copy file gets frontmatter: `type, campaign, awareness_level, traffic_source,
variant, word_count, date` (handoff fields for /boring-marketing-landing-page; the score lives in
brief.md). Append one line per asset to `./brand/assets.md` (not in Quick Mode).

**What's next** (pick 2-4):
- After page copy: `/boring-marketing-landing-page` to build and ship it (~15 min); for a local business,
  `/boring-marketing-first-screen-check` once it's live (~10 min)
- After ad copy: `/boring-marketing-paid-ads` for platform packaging and the test plan (~15 min)
- After any copy that captures leads: `/boring-marketing-email-sequences` for the follow-up (~15 min)
- Once real numbers exist: `/boring-marketing-performance-review` to turn the predictions in brief.md into priors

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.
