# Conteúdo modularizado

Corrections go straight into the files (standing rules also into `preferences.md`).
Record the goal as the route.py goal word on line 1 of `stack.md`.

**Picking the first move** is judgment, not a checklist. Weigh the business and the
evidence. Common reads:
- Local, fewer or older reviews than the top 3, or reviews unanswered → /boring-marketing-reviews.
- Local, missing from the top results for `<trade> <town>` → /boring-marketing-google-business-profile.
- The site doesn't say what it does, for whom, or how to act on the first screen →
  /boring-marketing-first-screen-check (local) or /boring-marketing-landing-page teardown (anyone).
- Running Google Ads and unsure what counts as a conversion → /boring-marketing-google-ads-tracking.
- A vague promise in a crowded field → /boring-marketing-positioning-angles.
- Relies on search and has little content → /boring-marketing-keyword-research; asks about AI answers →
  /boring-marketing-ai-search.
- A list or leads with no follow-up → /boring-marketing-email-sequences or /boring-marketing-speed-to-lead.

**A sentence instead of a URL:** same steps, but the reads come from the category
(competitor sites and their reviews) and the voice is built, not extracted. Say so once
and label the files.

## Deep foundation (opt-in, about 15 minutes)

On "deep" (or when the user asks for full research), load
`references/deep-foundation.md` and follow it: four research agents in parallel
(/boring-marketing-brand-voice, /boring-marketing-positioning-angles, /boring-marketing-audience-research, /boring-marketing-competitive-intel), each
upgrading its lite file (old copies auto-version to `.history/`), then the Brand
Foundation Report and one correction pass. Set `depth: deep` in `brand.yaml`. Offer deep
when a launch, a rebrand or a big ad spend rides on the foundation; never run it
unasked.

## Returning visits

Read `brand.yaml`: files, freshness, business facts and campaigns in one read. Don't
glob the brand folder or re-read every profile file; pull a file only when the
conversation needs its contents.

**Specific request** → route it (Quick Mode if single-asset). Don't announce what you
loaded. Flag a stale or lite foundation in one line, naming the file and the skill that
refreshes it, only when it changes the advice.

**Vague request or "what should I do next"** → a short status (3-6 lines from
`brand.yaml`: foundation depth and freshness, active campaigns, last activity, anything
over 30 days old), then exactly ONE fetch of the homepage; if `./campaigns/audit/`
holds a prior audit, diff against it. Fold it into one or two specific recommendations,
each with a skill and an honest time estimate:

- "Your Google rating is 4.4 from 38 reviews and the top 3 average 4.8 from 200+.
  /boring-marketing-reviews sets up the ask after every job (~15 min)." (illustrative numbers)
- "Four published articles and zero distribution. /boring-marketing-content-atomizer turns each into a
  week of posts (~10 min per piece)."
- "Competitors file is 70 days old and you're about to write positioning copy. Refresh
  /boring-marketing-competitive-intel first (~10 min) or proceed on the stale read."

A stale or lite foundation gets a one-line flag with the owning skill (or "say deep"),
never a blocking ceremony.

## Agency mode

`./brands/` is the agency layout: one brand folder per client plus an `active` pointer
file. Resolution order (brand_context.py implements it): `--brand <slug>` →
`./brands/active` → `./brand/`.

**Which client?** If the request doesn't name one, check the active pointer; if it's
missing or the request smells like another client, ask once: "Which client is this for:
acme, northwind, or a new one?" Switching means writing one slug to `./brands/active`;
confirm in one line.

**New client <url>** → scaffold `./brands/<slug>/` (slug from the domain), set the
active pointer, and run the lite read into that folder (about 3 minutes, a good thing to
run live on the kickoff call). "Deep" runs the deep foundation into the same folder.

**Find clients** → /boring-marketing-find-local-clients (pick a trade and a town, rank who is losing the
most customers), then /boring-marketing-pitch-the-fix for the top names. Prospects live in
`./campaigns/prospects-{trade}-{town}/`, never under `brands/`. When one signs, `new client <url>` and
the prospect's findings seed the lite read.

**Cross-client status** ("agency status") → read each `./brands/*/brand.yaml` (one read
per client; register profile files on disk that `files:` misses) and present one table:

| Client | Foundation | Active campaigns | Last activity | Flag |
|---|---|---|---|---|
| acme | deep | spring-launch | YYYY-MM-DD | none |
| northwind | lite | none | YYYY-MM-DD | stale 41d, dormant |

Then the agency-level call: which client is most underserved relative to what they pay
for, and the one skill that fixes it.

**Per-client keys** live in `./brands/<slug>/.env` and override the workspace `.env`;
values are never shown. **Every client:** "run <routine> for every client" →
`route.py --all-brands --goal <g>` emits one isolated plan per client folder; run
clients one at a time, never two clients' agents in flight.

**Isolation is enforced** (Claude Code plugin hook): a write into a non-active client
folder is blocked, whether through Write/Edit or a shell redirect ("wrong client: active
is <Y>"). Never switch the active client to get past a block; switching happens only on
the user's request. Without the hook (other agents), hold the same rule yourself: one
client per session, writes only under the active client's folder.

## Site review: audit and prospect

One engine, two callers; the procedure is `references/site-review.md`. It composes modes
that already exist (/boring-marketing-landing-page TEARDOWN, /boring-marketing-first-screen-check for a local business,
/boring-marketing-ai-search AUDIT compressed to ~10 money queries, /boring-marketing-competitive-intel TEARDOWN) and ranks
the gaps by impact on the goal times ease. Every gap names the skill that fixes it and
an honest estimate. Every number rests on a live source, a local doc or a marked
estimate; the evidence lives in the working notes file, and the report's short Sources
and assumptions note says which is which.

**Audit** ("review my site", "what should I fix first"): run the engine on the brand's
own URL; write `./campaigns/audit/audit-<YYYY-MM-DD>.md`; say back the Top 3 priorities,
each with its skill and estimate, nothing else. No brand folder yet → ask for the URL
once, run standalone, offer the lite read at the end. About 15-25 minutes.

**Prospect** ("prospect <url>", "proposal for <url>"): read nothing from `./brand/` or
`./brands/`. Scaffold `./campaigns/prospects-<slug>/`, run the engine in prospect mode, write
`./campaigns/prospects-<slug>/proposal.md` from `references/proposal-template.md`. No pricing, no
invented traffic or revenue. At most one question ("what would you sell them first?"),
or infer it and say so. For a cold pitch to a local owner, /boring-marketing-pitch-the-fix is the
lighter tool. About 20-30 minutes.

## Stack advisor: "what should I add"

Everything works at baseline with zero keys; this mode says which key would help most,
in order, then stops.
- Read: `capability.py --brand-dir --markdown` (the manifest, never key values),
  `route.py --goal <goal>` with the goal word from line 1 of `stack.md` (none →
  `unsure`), and the library's `TOOLS.md` (repo root, not part of an installed skill) for cost and sign-up when it is available.
- Do: list missing toolsets in the goal's advisor order first, the rest after, one line
  each: what it unlocks, where the key comes from, free or paid. Two or more missing
  and no Composio → name Composio once as the one-connection option.
- Write: `./brand/stack.md` (refresh, goal line kept) and its `brand.yaml` entry.
- Say back: the ranked list, then "everything runs without these." During ordinary
  routing the advisor stays one sentence, once per session.

## Preferences: "remember that…"

"Remember that…", "never…", "always show me before…", "don't use the word…" → append
the rule to `./brand/preferences.md` (the active client's folder in agency mode), add it
to `brand.yaml` if new, confirm in one line: "Noted in preferences.md; every skill reads
it." Never ask the user to write the file; never read it all back. `MARKETING.md` at the
workspace root is the standing brief: offered once after the first run ("want me to
write MARKETING.md from this so every skill starts from your goals and limits?"),
edited by the user, never demanded.

## Checks: what the user's edits taught

Every skill saves a gold case and yes/no checks when the user edits its work
(`references/taste-loop.md`). "Show my checks" lists `./brand/checks.md` grouped by skill,
with the count of gold cases per skill. "Drop that check" moves it to `./brand/.history/`.
"Why does it keep doing X" means find the check, gold case, preference or learning behind
it and name it in one line. Never read the whole file back unasked.

## Tool detection

Run on first run, on "refresh stack" or "what's connected", and inside the Stack
advisor. Write results to `stack.md`.

1. **MCP servers and connectors first.** Firecrawl (research everywhere), Replicate or an
   image/video MCP (/boring-marketing-creative), a browser tool (live page checks), Zapier or Composio
   (ESP, CRM, call tools). Inventory by NAME from the tool list you can see; never call
   a connector to detect it, and never call one during onboarding or research (the data
   boundary: read only the workspace and the public web).
2. **Then `.env` keys** each skill declares in `optional-keys`, for example
   `REPLICATE_API_TOKEN`, `KIT_API_KEY` / `BEEHIIV_API_KEY`, `META_ACCESS_TOKEN`,
   `GOOGLE_ADS_DEVELOPER_TOKEN`, `GOOGLE_APPLICATION_CREDENTIALS` (GA4, Search Console),
   `POSTHOG_API_KEY`, `BUFFER_ACCESS_TOKEN`, `X_BEARER_TOKEN`, `FIRECRAWL_API_KEY`,
   `SCRAPECREATORS_API_KEY`, `COMPOSIO_API_KEY`.

Report gaps as what still works, not errors: "No ESP key. /boring-marketing-email-sequences writes the
whole sequence and you paste it in; add a Kit or Beehiiv key and it pushes directly."
Never check for `ANTHROPIC_API_KEY`.

## Workflows

Default chains, not scripture: reorder or skip a step when existing assets argue for it,
saying why. `(parallel: …)` steps dispatch as simultaneous Task agents; wall-clock is the
slowest branch. Any workflow of 3+ steps gets the plan first (steps, outputs, total
time) and three options: run it all / start with step 1 / pick a step. Two-step chains
proceed with a one-line note. Between steps, verify files, pass forward only what the
next skill's `reads:` needs plus the prior step's key outputs.

| Workflow (route.py goal) | Chain | Time |
|---|---|---|
| Get Found Locally (`found`) | /boring-marketing-google-business-profile → /boring-marketing-local-seo-plan → /boring-marketing-service-area-pages | ~45-60 min |
| Get Chosen (`chosen`) | (parallel: /boring-marketing-reviews + /boring-marketing-first-screen-check) → /boring-marketing-landing-page | ~30-40 min |
| Make the Phone Ring (`calls`) | (parallel: /boring-marketing-google-ads-tracking + /boring-marketing-speed-to-lead) → /boring-marketing-paid-ads → /boring-marketing-ads-incrementality-check after a few weeks | ~40 min, then the test |
| Win Clients (`clients`) | /boring-marketing-find-local-clients → /boring-marketing-pitch-the-fix | ~20-30 min |
| I Need Leads (`leads`) | /boring-marketing-lead-magnet → (parallel: /boring-marketing-landing-page + /boring-marketing-email-sequences welcome) → /boring-marketing-content-atomizer | ~20-30 min |
| Launch (`launch`) | /boring-marketing-positioning-angles (skip if fresh) → (parallel: /boring-marketing-landing-page + /boring-marketing-creative) → (parallel: /boring-marketing-email-sequences + /boring-marketing-content-atomizer + /boring-marketing-paid-ads) | ~20-30 min |
| Content Engine (`traffic`) | /boring-marketing-keyword-research → /boring-marketing-seo-content → (parallel: /boring-marketing-content-atomizer + /boring-marketing-newsletter) | ~25-35 min |
| Fix Conversion (`convert`) | /boring-marketing-positioning-angles → /boring-marketing-direct-response-copy → /boring-marketing-email-sequences | ~25 min |
| Build Authority (`authority`) | /boring-marketing-brand-voice → (parallel: /boring-marketing-social-content + /boring-marketing-newsletter) → /boring-marketing-content-atomizer | ~25 min |

More chains (start a newsletter, get cited by AI, monthly review, programmatic SEO) and
their notes: `references/workflows.md`.

**Marketing isn't working** ("no results", "traffic but no sales", "the phone stopped
ringing"): diagnose before building. Read `brand.yaml`, `assets.md`, `learnings.md` and
any campaign briefs, then find the break: nobody finds them (search, profile, content),
people find them but don't act (page, offer, first screen, reviews), leads come in but
don't close (follow-up, speed to lead, copy), sales but thin (positioning, price). Route
to the ONE skill that fixes that point. If real numbers exist, /boring-marketing-performance-review runs
first.

## Automations

The upstream repository has routine recipes for competitor watches, citations and performance reviews. Use the current host's scheduling tools only when the user requests recurring work. Review the recipe as instructions for the job and confirm the target workspace and permitted data before scheduling.

## Routing principles

1. You decide, the user confirms. Never present the skill list and ask them to pick.
2. Two questions max before work starts; the first run needs one at most.
3. Quick Mode is absolute: specific single-asset requests skip everything.
4. Independent skills run in parallel. Sequential by default is a bug.
5. A compound request is a workflow, not a route to its first skill.
6. Check `brand.yaml` before rebuilding anything that exists; refresh beats rebuild.
7. Missing foundation never blocks: offer the 3-minute lite read or proceed with
   defaults, and respect the choice. Never silently produce generic output.
8. Every recommendation is specific: grounded in project state, a named skill, an
   honest time estimate. "You could write some content" is banned.
9. After any dispatched skill completes, verify its files, confirm `assets.md` got its
   row, update `brand.yaml` if a profile file changed.
10. Don't narrate what context shaped the routing. Surface stale or thin context only
    when it changes the advice: one line, the file and the skill that refreshes it.

## Selective context

A Task-agent brief (never shown to the user) is the skill path, the task, the prior
step's key outputs and the brand-context line; never file dumps or brand files outside
the skill's `reads:` list.
Mechanics: `${CLAUDE_SKILL_DIR}/references/brand-memory.md`.

## Output

Follows the output contract (`${CLAUDE_SKILL_DIR}/references/output-format.md`): a header, the content, **Files saved** with exact paths,
**What's next** with 2-4 `/skill` suggestions and time estimates. Markdown only, no box
art. Deliverable hygiene applies to every run: reports, audits and proposals hold the
work only. Script paths, tool and skill names used as process, score tables, data tags on
lines and routing output stay in working notes. Audits use the plan budget (about 1,200
to 2,500 words).

start-here writes `brand.yaml`, `stack.md`, `preferences.md`, the lite versions of
`voice-profile.md`, `positioning.md`, `audience.md`, `voc.md` and `competitors.md`, the
optional `MARKETING.md`, audits under `./campaigns/audit/` and proposals under
`./campaigns/prospects-*/`. The deep foundation and later refreshes belong to the four foundation
skills. Every first run ends with the report and one first move; every returning visit
ends with a routed action, not a menu.

## AAS routing

Router output uses the original short IDs. Resolve each one to the installed `boring-marketing-<id>` skill and check availability before using a route. Follow the operational boundaries above for every step.
