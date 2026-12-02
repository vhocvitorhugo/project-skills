# Conteúdo modularizado


## P3 — Feature requests
- **{App} — {request}** ({rating}★, {date}, source: {public reviews URL or not captured}) — {log it / already exists → reply with where to find it}

## Needs human read
- **{App}** ({rating}★, {date}, source: {public reviews URL or not captured}) — {no keyword matched; what a human should look for}{, or: ownership: not supplied — app name on neither list}

## Competitor watch
- **{Competitor} — {signal}**: {what it implies for our roadmap, copy, or positioning}

## Decisions this week
- {one decision or experiment, with the row(s) that motivated it}
```

Open the summary line with the counts, e.g. *"Triaged 8 rows supplied: 3 incident risk,
2 repeated friction, 1 pricing confusion, 1 feature request, 1 needs human read — first pass,
not human-checked."*

### Step 5: Self-check before you hand it over

Refuse to deliver until every line is true:

- [ ] Every item names its bucket and priority from the rubric above, and nothing else.
- [ ] Every item carries a source link or an explicit `source: not captured`.
- [ ] Every P0–P3 item is an app on the `owned` list; every competitor row sits in competitor
      watch; every unlisted app name says `ownership: not supplied` under needs human read.
- [ ] No review text, rating, date, app name, or URL appears that was not supplied.
- [ ] Every unverified item says *first pass — not human-checked*; nothing claims a human check
      that did not happen.
- [ ] Claims are phrased as reports ("the reviewer reports…"), not as findings about the code.
- [ ] The scope line says how many rows were supplied and makes no coverage claim.
- [ ] No promise about revenue, ratings, outcomes, or compliance appears anywhere.
- [ ] No private data survived into the output.
- [ ] Nothing was sent, posted, or published — the brief is a draft for the team.

## Examples

### Example 1: Worked example — eight rows in, first pass out

These eight fictional rows are the worksheet's own example set, so the two tools can be compared
directly. Two of them are deliberately 4★ and 5★, to exercise the feature-request and
needs-human-read buckets.

Ownership context, collected before any of it is classified:

```text
owned: Example Popup App, Example Currency App, Example Reviews App
competitors: (none supplied)
```

```text
1 | Example Popup App | The editor shows a blank screen and the popup won't load. We are losing sales every day.
2 | Example Popup App | The overlay can't close on mobile and it blocks the checkout button.
1 | Example Currency App | Conversion is broken at checkout and we were still billed for the month.
3 | Example Currency App | Setup took hours and the settings screen is confusing. Support was slow to reply.
3 | Example Reviews App | The widget looks fine but the template editor is confusing and hard to use on a tablet.
2 | Example Currency App | We kept getting charged after uninstalling, and the pricing page never mentioned this.
4 | Example Reviews App | Great app, but I wish it could export reviews to CSV. Please add filtering by country.
5 | Example Reviews App | Does what it promises and support replied the same day.
```

First pass over those rows:

```text
row 1 → P0 incident risk
row 2 → P0 incident risk
row 3 → P0 incident risk (secondary: pricing confusion)
row 4 → P1 repeated friction
row 5 → P1 repeated friction
row 6 → P2 pricing confusion
row 7 → P3 feature request
row 8 → needs human read
```

**Explanation:** Rows 4 and 5 both matched `confusing`, so they are flagged as a repeated theme —
two rows, which is a cluster to watch, not yet the three that trigger escalation. Row 3 is a
single P0 item with pricing recorded as secondary, never two items. Row 8 matched nothing and
stays unjudged. All three app names are on the `owned` list, so every bucket above is the team's
own queue and competitor watch is empty; had `Example Reviews App` been listed as a competitor
instead, rows 5, 7, and 8 would move there and none of them could become a P0. None of these rows
carried a source URL, so each item would read `source: not captured` until the team supplies the
listing links.

### Example 2: A row that carries its source link

```text
1 | Example Popup App | 2026-07-28 | https://apps.shopify.com/example-popup-app/reviews?ratings%5B%5D=1 | The editor shows a blank screen and the popup won't load. We are losing sales every day.
```

Rendered into the brief:

```markdown
## P0 — Incident risk
- **Example Popup App — editor reported blank, popup reported not loading** (1★, 2026-07-28, [source](https://apps.shopify.com/example-popup-app/reviews?ratings%5B%5D=1))
  - Reviewer reports: the editor shows a blank screen, the popup does not load, and they are losing sales daily.
  - Status: first pass — not human-checked
  - Reproduced: not yet attempted
  - Next action: attempt reproduction on a development store today — owner {name}, due {date}
```

**Explanation:** It files as a P0 only because `Example Popup App` is on the `owned` list; the
same row from a competitor listing would render under competitor watch instead. The wording stays
a report ("the reviewer reports"), the status stays *first pass — not human-checked* until a
person verifies it, and the source link is the listing's public reviews page with the rating
filter kept — the App Store has no per-review permalink.

## Best Practices

- ✅ **Do:** keep one review in exactly one bucket, and record extra matches as secondary notes.
- ✅ **Do:** carry `source: not captured` forward when a row has no link, so the gap is visible.
- ✅ **Do:** label every unverified item *first pass — not human-checked*, including in the summary.
- ✅ **Do:** phrase every finding as a customer report, not as a confirmed defect.
- ✅ **Do:** state how many rows were supplied and refuse any coverage claim beyond them.
- ❌ **Don't:** fetch reviews, scrape listings, or ask for support tickets, emails, or order data.
- ❌ **Don't:** invent a rating, date, app name, or URL that was not supplied.
- ❌ **Don't:** send, post, or publish anything — including a developer reply to a reviewer.
- ❌ **Don't:** promise a revenue, ratings, or compliance outcome from any suggested action.

## Limitations

- Keyword matching is **English-only**. Non-English reviews match nothing and land in
  needs-human-read; that is the correct outcome, not a bug to work around by translating first.
- The rubric misses sarcasm, irony, and context, and can misfile a review that mentions
  "checkout" or "missing" in passing.
- It sees only the rows the person supplies. It cannot know a listing's full review history, the
  team's error tracker, or their support inbox.
- It cannot verify anything. Every P0 it produces is a *candidate*, not a confirmed incident,
  until a person reproduces it.
- It does not replace environment-specific validation, testing, or expert review. Stop and ask
  for clarification if required inputs, permissions, or safety boundaries are missing.

## Security & Safety Notes

- **No commands, no network, no credentials.** This skill runs on pasted text only. It must not
  fetch listings, call APIs, or read files outside what the person supplies.
- **Private data is a stop condition.** If support tickets, merchant emails, order records,
  personal contact details, or internal telemetry appear in the input, stop, name the affected
  rows, and ask for them to be removed before continuing.
- **No outbound messaging.** The output is a draft handed back to the team. Sending email,
  posting a public developer reply, opening a ticket, or contacting a reviewer is out of scope
  under every circumstance (hard rule 7).
- **Reviewers are people.** Do not name, profile, or speculate about a reviewer; refer to
  "the reviewer".
- **No promises.** No revenue, ratings, ranking, legal, or compliance claims belong in a brief.

## Common Pitfalls

- **Problem:** The Shopify App Store has no stable per-review permalink.
  **Solution:** Cite the listing's public reviews page, keep the rating filter if one was used
  (`…/reviews?ratings%5B%5D=1`), and pin the item with the review date plus the reviewer's first
  few words so a human can find it again.
- **Problem:** `checkout` is the noisiest keyword in the set — it fires on "we love the checkout
  upsell".
  **Solution:** A P0 whose only evidence is the word `checkout` is a needs-human-read row wearing
  a P0 badge. Say so instead of promoting it.
- **Problem:** `missing` and `error` cross buckets — "missing a dark mode" is P3, "settings page
  errors out" is P0.
  **Solution:** Primary-bucket order resolves the collision mechanically; the human pass fixes
  the ones where it guessed wrong.
- **Problem:** A competitor's incident looks worse than anything on the team's own listings.
  **Solution:** It still goes to competitor watch. A competitor's P0 is never yours.
- **Problem:** One review gets split across two sections, double-counting the same merchant and
  inflating every count in the summary line.
  **Solution:** One review, one item. Secondary matches are annotations.
- **Problem:** The free in-browser worksheet parses three fields and folds everything after the
  second `|` into the review text, so a five-field row displays its date and URL inside the quote.
  **Solution:** Paste the short form into the worksheet and keep the long form here.

## Related Skills

- `@customer-research` — when the goal is broader voice-of-customer synthesis rather than
  prioritizing a specific set of low-star review rows.
- `@shopify-apps` — when the next step is actually building or fixing the Shopify app behavior a
  triaged P0 points at.
- `@before-you-build` — when a P3 feature request needs product-risk review before it becomes
  roadmap work.

## Additional Resources

This skill packages the public rubric behind **Shopify App Review Brief**, an independent
open-source project that is not affiliated with or endorsed by Shopify Inc. or any app developer.
The same four dimensions, priorities, keyword lists, and suggested actions are published in three
places:

- [Manual guide, tie-break rules, and brief template](https://alfredtech2026.github.io/shopify-app-review-brief/guides/shopify-app-review-triage.html)
- [Free in-browser worksheet that automates the first pass](https://alfredtech2026.github.io/shopify-app-review-brief/tools/review-triage-worksheet.html)
- [Two worked sample briefs over real public reviews](https://alfredtech2026.github.io/shopify-app-review-brief/#samples)

Upstream source repository: [alfredtech2026/shopify-app-review-brief](https://github.com/alfredtech2026/shopify-app-review-brief) (MIT).

## Counting and uncertainty rules

Missing dates cannot support the 60-day escalation or age discount; leave both unapplied and state date not supplied. Deduplicate identical supplied rows before treating them as independent repetition, preserve their source references, and group themes per owned app before cross-portfolio aggregation. Do not infer multiple merchants or recurrent defects from duplicate text. P1 means a friction candidate on first pass, not confirmed recurrence. Escalation thresholds are this rubric’s queue policy, not validated incident severity.

A missing action owner remains `unassigned` with assignment as the next action; do not invent a name or omit the row. Human verification can be recorded as a minimal outcome supplied by the team without requesting private tickets or telemetry. Public text can still contain personal details: exclude unnecessary identifiers from the brief. No resources, worksheet output or real reviews were fetched or verified in this review.
