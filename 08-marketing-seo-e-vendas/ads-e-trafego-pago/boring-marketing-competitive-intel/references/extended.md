# Conteúdo modularizado

   Services Ads at the very top (the "Google Guaranteed" or "Google Screened" boxes).
   Free ways to see them: a phone search in the area at two different times of day (ads
   rotate and budgets run out), or the Ad Preview and Diagnosis tool inside any Google
   Ads account, with the location set to the city. Google's Ads Transparency Center
   then shows each advertiser's other ads by name or domain; it can't search by keyword.
4. **The roster** is the top 3 in the map plus the top 2 or 3 advertisers, deduplicated:
   usually 4 to 6 businesses. Record where and when you searched; it goes in the note.

### Phase L2: Evidence per rival

Same rules as Phase 2 (check the web first, one subagent per rival, the same per-subagent
budget of 40 fetches and 8 minutes, verbatim quotes, `UNVERIFIED` and `NOT FOUND` instead of guesses). Google Maps
listings don't come through a plain page fetch, so the listing fields come from a
browser, the user's phone or pasted text; say which, once, in the closing note. Six surfaces per rival:

1. **The map listing:** rating, total reviews, new reviews in about the last 90 days,
   newest review date, owner replies on the latest 20, primary category, hours claimed.
2. **The ads:** headline and description verbatim, the promise in them (24/7, same-day,
   a price, free estimate, an offer), Local Services badge, where the ad sends people.
3. **The page the ad opens:** does its first screen on a phone repeat the ad's promise,
   is the number one tap, is the rating shown.
4. **Prices, if shown anywhere:** trip or dispatch fee, flat prices, coupons, financing,
   free estimates. "Call for pricing" is a finding.
5. **Reviews:** the newest ~30 and the 1 to 3 star reviews from the last two years,
   tagged by complaint theme, with verbatim quotes.
6. **Trust basics:** years in business, license shown, guarantee, real or stock photos.

### Phase L3: Synthesis

1. **The scoreboard:** one row per rival (and the business): map position, rating,
   reviews, ~90-day pace, reply share, the ad promise, whether the page keeps it, prices
   shown.
2. **The promise map:** the local positioning map. Saturated promises (3 or more rivals
   say "24/7" or "family owned"), promises that are claimed but broken (the ad says
   same-day, the page never says it, the reviews complain about waiting days), and
   promises nobody makes.
3. **The top 5 complaints across all rivals' reviews**, ranked by count and recency,
   with quotes. These are the gaps customers have already named.
4. **The 3 exploitable gaps,** each with the evidence, why the rivals can't easily close
   it (a franchise call center, commission-driven upsells, a service area too wide to
   keep a time window), and the move.

Mediocre vs good, for the sample business Hartline Plumbing, Dallas TX (illustrative):

> **Mediocre:** "Competitors have some bad reviews about scheduling."
>
> **Good:** "All three map-pack rivals run 'same-day' ads. Two of their ad pages never
> say it, and 11 of their 40 most recent 1 to 3 star reviews are about waiting two or
> more days for a tech. Hartline dispatches from one yard ten minutes from the middle of
> its area and can promise a two-hour window. The move: the window in
> the page headline, the window in the ad, and a review pace that proves it."

Write `./brand/competitors.md` with a `## Local market` section (the search, where and
when it was run, the scoreboard, the promise map, the complaints, the gaps) plus local
lines in `Watch baseline` (rating, review count, pace, ad promise) so WATCH mode can diff
them. The file header carries `Data: LIVE (<n> rivals, map searched from <place> on <date>)`; in chat, say it once in the note in plain words ("map searched from the shop's side of town on Nov 13").

---

## Output

All modes follow the four-section contract (`start-here/references/output-format.md`): deliverable header with date and what the work is for, the synthesis content (never raw packs in chat), one **Sources and assumptions** note (plain words: what was read and when, anything marked unverified or not found, what to confirm; 10 lines at most), **Files saved** with exact paths and (new)/(updated) markers, **What's next**. Length: a teardown, ad recon or local report runs about 1,200 to 2,500 words; a watch report is as long as its changes.

| Mode | Writes |
|---|---|
| TEARDOWN | `./brand/competitors.md` (+ `.history` version), `./campaigns/competitive-intel/<date>-evidence.md`, `brand.yaml` |
| WATCH | `./campaigns/competitor-watch/<date>.md`, competitors.md refresh, `brand.yaml`, `assets.md` |
| AD RECON | `./campaigns/ad-recon/<date>-<category>.md`, competitors.md ads-lines refresh, `assets.md` |
| LOCAL | `./brand/competitors.md` with the `## Local market` section (+ `.history` version), the evidence file, `brand.yaml` |

Quick Mode: a narrow ask ("what does X charge?", "is Y running ads?") gets a single-competitor, single-surface answer: one subagent, no roster ceremony, no file rewrite unless the user asks. Deliver, then a one-line what's-next.

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.

## What's next

- `/boring-marketing-positioning-angles`: the positioning map's saturated/contested/white-space triage is its direct input; pick the angle the category left open (~15 min)
- `/boring-marketing-paid-ads`: counter-position against the over-bought hooks from ad recon (~20 min)
- `/boring-marketing-audience-research`: competitor review complaints found here become VoC mining targets (~20 min)
- Schedule the watch: run `/schedule` with the weekly competitor-watch prompt (`automations/routines/weekly-competitor-watch.md` in the library repo) so WATCH mode runs without you (~5 min)
- After LOCAL mode: `/boring-marketing-reviews` to close the review pace gap and answer what's owed (~20 min); `/boring-marketing-landing-page` to put the winning promise on the page the ads open (~30 min)
