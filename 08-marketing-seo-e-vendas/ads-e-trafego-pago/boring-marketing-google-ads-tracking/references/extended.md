# Conteúdo modularizado

In one account, two new Search campaigns lost almost nothing to budget and most of their missed impressions to rank. More budget would have changed nothing.
A month later a single broad campaign there lost most of its missed impressions to budget. That time the constraint was money.

**Recommendations, one at a time.** Turn off auto-apply. Judge each on this account's
data: "Bid more efficiently with Maximize conversions" is correct once conversions are
recorded; Search partners is a decline while campaigns are rank-limited; adding a business
logo is free; Customer Match to exclude existing customers stops paying for people who
would call anyway.

## If the business sells online

The method holds; the paths change. Map purchase, trial or account signup, demo booked,
and add to cart instead of calls. Purchase carries its real value and bids once it records
about 30 a month per campaign (then Maximize conversion value or a ROAS target); add to cart
and page-depth events stay secondary. A store that also takes phone orders keeps the call
paths too. For a software or high-ticket business where the lead closes weeks later, the
offline upload of closed deals plays the paid-job role, promoted on the same volume rule.
The double-counting trap is the same (an Ads purchase tag plus an imported GA4 purchase,
both primary), and so is the impression share read before any budget raise.

## API path (optional)

With a Google Ads developer token, read the same facts in minutes and script the fixes.
We use the Google Ads API for this: it is free, with a developer token and OAuth. Without
it, the Google Ads UI and Tag Assistant path above does the same job.
**Load `references/api-path.md`** for the read queries, the customer conversion goal fix
(resource names use enum names, `customers/{id}/customerConversionGoals/PURCHASE~CALL_FROM_ADS`;
the numeric form returns a request error) and the dry-run rule. Reads are free to run.
Every write follows hard rule 1.

## Output

Length: about 1,200 to 2,500 words. Write
`./campaigns/<business-slug>/google-ads-tracking.md`, a report the owner or client can
read:

1. `## GOOGLE ADS TRACKING AUDIT: <business>` and one line: the date and what the audit
   is for.
2. **The finding:** two or three sentences. What Google counts against what the business
   got last month.
3. **Fix list:** each step, where it's done, who does it, status (done, verified).
4. **Lead paths and conversion actions, now and target:** one table, one row per lead
   path, with what counts it now and what should (primary or secondary, count, window,
   30 and 90 day counts, the change). Hidden or duplicate actions get a row only when
   they matter.
5. **Proof:** the checks that passed, with dates. The 7-day non-zero check comes last.
6. **Bidding and budget:** current strategy, the switch criterion and date to recheck,
   impression share read, recommendation verdicts.
7. **Sources and assumptions:** one short note. What the audit read and when, in plain
   words (the account screens, the API, or screenshots), the owner's lead count it was
   judged against, and what is missing. No site URL, account access or lead count means
   one line saying so. Never run Tag Assistant or a tracking check against a placeholder
   domain.

The raw reads (the full action dump, campaign columns, query output) stay in
`notes.md`. No script paths or commands in the report.

Append one line to `./brand/assets.md`. Files first, then a short chat summary per
`start-here/references/output-format.md`.

**What's next:**
- `/boring-marketing-ads-incrementality-check`: if local actions, brand terms or Performance Max carry most
  of the conversions, test whether they bring calls the business wouldn't get anyway
  (~20 min to plan, 3 to 6 weeks to run)
- `/boring-marketing-speed-to-lead`: calls are counted but jobs aren't booking; check how many are missed
  and how fast they're called back (~20 min)
- `/boring-marketing-paid-ads`: with a signal Google can learn from, write the ads and the test plan
  (~20 min)
- `/boring-marketing-performance-review`: once a month, read leads against the phone log (~10 min)

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.
