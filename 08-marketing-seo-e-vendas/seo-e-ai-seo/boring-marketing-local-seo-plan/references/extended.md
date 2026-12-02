# Conteúdo modularizado

Before handoff, check the plan against these privately and fix what fails:
- The headline names who wins instead and points at a dated check. A score or a list of twenty findings fails.
- The page list is complete and ordered: every page with its URL, title tag, target week and a "rests on" line. A plan that defers most page decisions fails.
- The profile checklist goes field by field with the exact change, and the calendar has 13 dated weeks.
- Every page decision rests on demand evidence, a ledger row and a dated observation of who wins (kept in evidence.md).
- Every number keeps its geography, its date range and its null or zero. No cell becomes a page because of volume alone.
- Holds are one line each, each with its reason, and fewer than the pages on the list.
- **Client-ready text keeps the brief's facts exactly.** The headline, title tags, the profile description and page outlines use the brief's words for every count, license, year and promise. "22 techs" stays "22 techs"; it never becomes "22 licensed plumbers". Anything the brief or the site doesn't say goes on the owner-to-confirm list, not into the text.
- The owner-confirm list is short, explicit and written in plain words.

## Output

Write two files (version older copies to `./campaigns/local-seo/.history/` first):
- `./campaigns/local-seo/plan.md`, for the owner or the client, in plain words;
- `./campaigns/local-seo/evidence.md`, the working file: the capability ledger, the full market map, every observation with its query, place, date and device, and the evidence watermarks (source, date range, coverage, limits).

The plan, in this order:

1. `## 90-DAY LOCAL SEO PLAN for <business>` with the date, the depth run (Quick, Standard or Full) and the data label.
2. **The headline.** One sentence naming who wins instead, in the owner's words, with the check behind it: "When someone in Garland searches 'water heater repair near me', <competitor> comes up first and Hartline isn't in the top 20."
3. **Three vitals,** short values the owner can repeat: "outside the top 20 in 4 of 5 towns", "named in 0 of 6 AI answers", "11 of the last 40 reviews unanswered".
4. **The three costliest gaps,** costliest first: the fact, why it costs in one sentence the owner would nod at, the competitor who wins it, the evidence.
5. **Fix first:** the one move to start with, what it involves, the owner's time, and how we'll know it worked within a month or two. Say so plainly when part of it is a longer climb (a map pin far from the town).
6. **Ready to use this week,** finished, true to the brief, nothing to fill in: the
   homepage first screen rewritten around the strongest review line, the Google profile
   description (750 characters at most), replies to the unanswered or weak reviews (up to
   5), and the text that asks for a review after each job. Skip a piece only when the brief
   gives nothing true to write it from, and say which in one line.
7. **The page list** (Phase 8), complete and in build order.
8. **The Google profile checklist** (Phase 8), field by field.
9. **The 90-day calendar** (Phase 8), 13 dated weeks.
10. **Where you stand:** a compact market map (services × towns, each cell with its map pack position and status: **win** at 1 to 3, **close** at 4 to 10, **losing** at 11 or absent, **not served**, **unknown** when the check failed) and who the AI answers name instead, per service.
11. **Holds,** one line each, only if there are any.
12. **How we'll know:** the baseline numbers and what gets re-read at day 30 and day 90.
13. **Owner to confirm:** the facts the plan needs in writing.
14. **Built from:** a short note, 10 lines at most, with no appendix after it: the sources with their date ranges, the depth, and, when the plan is thin, one named gap ("no job records yet, so town pages rest on reviews and the owner's word") with one offer to fill it.

Say positions the way an owner hears them: 4 to 7 is "just outside the top three", 8 or lower is "well below the top three that get most of the calls". No scores, no dollar figures for what they're losing, no script paths or tool commands, and never "optimize your Google Business Profile" where the exact change (this category to that one, these services with these prices) belongs. Load `references/quality-bar.md` for a strong and a weak version of the plan, the page list, the calendar and each deliverable it hands off.

Append one line to `./brand/assets.md`. In chat: the headline, the three vitals, the fix-first move, the first three pages on the list with their weeks, **Files saved**, **What's next**.

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.

## What's next

- `/boring-marketing-service-area-pages` writes the town pages and the areas-we-serve page this plan approved (~30 min).
- `/boring-marketing-google-business-profile` for cells where the page is fine but the map pack is lost (~20 min).
- `/boring-marketing-seo-content` writes the job stories and articles (~20 min each).
- `/boring-marketing-reviews` when the gap is review count or pace against the top 3 (~15 min).
