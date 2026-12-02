# Conteúdo modularizado

Write before summarizing in chat:

- `./campaigns/<name>/ads/copy/<platform>.md`: one file per platform, one section per ad
  headed by hook and format ("Proof hook, video"), every field within platform limits, and
  the ad name for the upload (cell ID and version) on one line
- `./campaigns/<name>/ads/campaign-plan.md`: the short test plan. Structure and why,
  budget split, audience settings, which hooks and formats go first and why, what each
  test answers, the kill and scale rule in numbers, the UTM pattern once, launch checklist
- `./campaigns/<name>/ads/creative-briefs/<cell-id>.md`: per selected cell
- Update `ad-matrix.json`: selected cells → `status: "copy-ready"`
- `./campaigns/<name>/notes.md`: score history, priors applied, routing and tool output.
  Saved, never pasted
- Append one line per file to `./brand/assets.md`

Chat, in the order the client will use it: header; sample ads for the lead hook (the full
set is in the files); the test plan in a few lines; one Sources and assumptions note
(what the copy rests on, the assumed CPA and budget, what is missing, anything to
confirm); files saved; what's next. No score table, matrix status, or script and tool
output.

---

## Mode 2: POLICY CHECK

The compliance pass. Run on pasted copy, a copy file, or the output of Phase 3. Flag →
classify → rewrite. A rewrite must preserve the hook's psychology; a compliant ad that
lost its hook is a different kind of rejection.

**Meta violations that actually catch people:**

- **Personal attributes.** Ads may not assert or imply knowledge of personal
  attributes: health, finances, race, religion, age, sexual orientation, criminal
  record. "Are you struggling with debt?" implies Meta knows the viewer's finances,
  so it is flagged. Rewrite to third person or the condition itself: "Debt consolidation,
  explained in plain English" / "Most people overpay on X." The word "you" + an
  attribute is the tell; "other people like you" framing passes.
- **Before/after and unrealistic outcomes.** Body transformation images, "lose X lbs in
  Y days", income screenshots. Rewrite to process or capability claims with timeframes
  removed or substantiated.
- **Special ad categories** (credit, employment, housing, social/politics): targeting
  restrictions apply account-side; flag so the user declares the category, because running
  undeclared is an account-level risk, not just an ad rejection.
- **Financial/health restricted verticals:** guaranteed returns, cure/treatment claims,
  supplement promises. These need disclaimers at minimum and are often category-gated.

**Google editorial and claims rules:**

- **Superlatives without proof.** "Best", "#1", "cheapest" require third-party
  verification visible on the landing page. Either cite the source in the ad/page or
  rewrite to a specific, ownable claim ("rated 4.8/5 by say 2,000 customers" beats
  "best-rated").
- **Trademark.** Competitor brand names in ad text get disapproved without
  authorization (bidding on the keyword is allowed; using the mark in copy is not).
- **Editorial:** excessive caps, "$$$", gimmick punctuation, repeated exclamation,
  vague CTAs, display URL ≠ destination domain.
- **Misrepresentation:** the offer in the ad must exist, unaltered, on the destination.

**LinkedIn:** professional-context standards: no clickbait constructions, ROI claims
need a methodology or footnote, testimonials from identifiable people.
**TikTok:** no fake UI elements or fake interactivity, no other platforms' watermarks,
disclosure for synthetic/AI-generated people, regulated-vertical age gates.

Output: a table of flags with the columns `ad or line · platform · rule · severity (REJECTION /
ACCOUNT RISK / DELIVERY DRAG) · compliant rewrite`, saved to
`./campaigns/<name>/ads/policy-review.md`. Ads are named by hook and format; clean ads are
not listed. State plainly, once: this is a platform-policy pass, not legal review;
regulated verticals (health claims, financial products, alcohol, etc.) need counsel.

---

## Mode 3: RESULTS REVIEW

Input: a pasted platform export (Meta Ads Manager / Google Ads CSV) or screenshots,
or, if API keys are present, a read-only pull (see API access below). Also read
`ad-matrix.json` for the cells and the target CPA from campaign-plan.md (or ask for
break-even CPA; without it there is no honest verdict, only vibes).

**Map rows to cells** via ad name or utm_content. Rows that map to no cell get flagged,
not silently dropped: unmapped spend is a naming-discipline bug worth surfacing, in
plain words ("$220 went to ads that don't match the test plan").

**The judgment threshold comes before the verdict.** A cell must spend roughly **2×
target CPA** before it earns any verdict at all. At a $50 target CPA, a cell with $60
spent and zero conversions is "keep running", not "kill". At 2× CPA spend, a
true-at-target cell would have produced ~2 conversions, so zero starts to mean
something. Also check recency: conversions are modeled and report up to ~72h late, so
never kill anything on data less than 3 days old (detail in
`references/ads-judgment.md`).

**Before any verdict, check the conversions are real.** Platform counts are claims. If a
campaign's conversions are mostly Google-hosted local actions ("Business profile" calls,
"Get directions"), branded search, retargeting or view-through, its CPA is the platform's
opinion. For a business where leads phone in, compare against the phone log; for a store,
against new-customer orders. Route a suspect campaign to `/boring-marketing-ads-incrementality-check` before
scaling it.

Then, per cell that clears the threshold:

- **KILL**: ≥2× target-CPA spend with zero conversions, or CPA above ~1.5× break-even
  with no improving trend. Show the math in the verdict, not just the label.
- **SCALE**: CPA at or under target with stable trend. Default raise: **+20-30% per
  day**, not doubling; large jumps reset the learning phase and the winner's CPA too.
- **ITERATE**: the diagonal reads: if one hook wins across formats, write new
  formats/creative for that hook; if one format wins across hooks, run the untested
  hooks in that format. From a single winner, two moves: keep the angle and change the
  format, or keep the format and change the hook (the first line or first 3 seconds).
  Name the recommended round-2 cells explicitly (existing `planned` cells from the
  matrix, `-v2` variants of winners, or `var-format-<name>` and `var-hook-<n>` variants).
- **REFRESH**: a winner whose cost per result has climbed. Check the delivery column
  for Meta's "Creative limited" or "Creative fatigue" label and the frequency trend
  ("Creative volume, cadence and fatigue" in `references/ads-judgment.md`). The fix is a
  materially different ad on the same angle, not a recolor or a crop.

Output:

- `./campaigns/<name>/ads/results-<YYYY-MM-DD>.md`: per-ad table (spend, CPA/CTR,
  verdict + math), the hook × format read, round-2 recommendations, then one Sources
  and assumptions note (the export and date range, where the target CPA came from, how
  much of the conversion count is platform-modeled or local-action). Ads are labeled by
  hook and format, and each ad's upload name is in its copy file.
- Update `ad-matrix.json`: per-cell `results` blocks and statuses
  (`live`/`paused`/`completed`)
- **Draft learnings entries** in the structured format, saved under "Draft learnings" in
  `./campaigns/<name>/notes.md` (not pasted):
  `- [YYYY-MM-DD] [paid-ads] hook=proof beat hook=direct on CPA 1.8x (n=6 cells,
  $1,400 spend, source: meta-export)`. `/boring-marketing-performance-review` owns `learnings.md` and
  picks them up. Append directly only if the user explicitly says to save them.

---

## Mode 4: AD RECON (handoff)

Competitor ad intelligence is `/boring-marketing-competitive-intel`'s ad-recon mode. Don't duplicate
it. For a quick look before a round, the free 10-minute Ad Library check (search the
brand's Page, filter to active ads, read the "Started running on" dates, log format,
angle, hook and offer) is step 1 of `${CLAUDE_SKILL_DIR}/../boring-marketing-creative/modes/ad-creative.md`,
with `${CLAUDE_SKILL_DIR}/../boring-marketing-creative/scripts/ad_library.py` to pull the ads and
`${CLAUDE_SKILL_DIR}/../boring-marketing-creative/references/ad-formats.md` to name their formats.
`/boring-marketing-competitive-intel` pulls 5-8 advertisers' live ads and classifies every hook into this same
taxonomy (direct/question/proof/contrarian), writing
`./campaigns/ad-recon/<date>-<category>.md`. Use that brief here to weight the matrix:
hook rows the category over-buys are saturated (win only on proof or specificity);
hook rows nobody runs are the cheap tests. If the brief exists, read it during Phase 1
cell selection; if the user asks for competitor ads, route there first.

---

## API access (optional)

If `META_ACCESS_TOKEN` (Meta Marketing API) or Google Ads API credentials
(`GOOGLE_ADS_DEVELOPER_TOKEN` + OAuth config) are present in `.env`/stack.md, two
levels apply:

- **Read-only** (insights, campaign status, spend pulls for RESULTS REVIEW): use
  freely; the account and date range go in the Sources and assumptions note.
- **Writes** (create/modify/pause campaigns, ads, budgets, audiences): **never without
  explicit confirmation.** Show the exact planned mutation (object, field, before →
  after) and proceed only on an explicit yes for that specific change. No batch
  approvals, no "while I'm in there." The default deliverable of this skill is
  upload-ready files; API writes are an opt-in convenience, not the path.

**What we use.** For Meta, the official Ads MCP server and Ads CLI let an agent read and
manage ads through Meta's own connector, free with an ad account. Turn it on in Meta
Business Suite, Settings, Integrations, Ads MCP server (docs: Ads AI Connectors on
developers.facebook.com). For Google, we use the Google Ads API, free with a developer
token and OAuth. Without either, a pasted export or screenshots do the same read, and the
upload-ready files are still the deliverable. Every write still waits for the explicit
yes above.

To create Meta campaigns from these files through the API (permission chain, preflight,
PAUSED creation, tracking proof), hand off to `/boring-marketing-meta-ads`. For Google Ads conversion setup,
goal biddability and the bid strategy switch, hand off to `/boring-marketing-google-ads-tracking`.

---

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.

## What's next

Pick the 2 to 4 that fit where the campaign is:

- Before launch: `/boring-marketing-google-ads-tracking` so Google counts calls and forms and bids on
  them (~20 min), or `/boring-marketing-meta-ads` to create the Meta campaign PAUSED with tracking proven
  (~30 min). `/boring-marketing-creative` produces the briefed assets, named by cell ID (~20 min).
- Before scaling: `/boring-marketing-ads-incrementality-check` when a campaign's conversions lean on
  Business Profile actions, brand terms or view-through (~20 min to plan).
- After results: `/boring-marketing-performance-review` for the full-funnel read that writes the learnings
  (~10 min); `/boring-marketing-direct-response-copy` to match the landing page headline to the winning
  hook (~15 min); `/boring-marketing-competitive-intel` ad recon before round 2 (~15 min).
- Leads arrive but don't book: `/boring-marketing-speed-to-lead` before touching the ads (~20 min).
