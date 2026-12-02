# Conteúdo modularizado


For a NEW project with no locked style and real campaign scope, offer (don't impose)
a direction exploration, default five: the category-safe one, its opposite, one
borrowed from another industry, one emotion-first, one convention-breaker; fewer when
the brief is narrow. Generate small, present with strategy/vibe/risk per direction, let
the user pick or combine ("lighting from 2, composition from 4"), then write a **style
lock** (palette, exact lighting phrase, composition rules, technical reference,
anti-patterns) into the campaign directory and reference it in every subsequent prompt.

Skip exploration when: a style lock or template already exists, the request is
specific, it's a follow-up asset, or the user says skip. Quick Mode always skips.

Consistency at scale = brand prefix + locked phrases + fixed seeds + reference images
(techniques: VISUAL_INTELLIGENCE.md Part 10).

## Batch & campaign scale

3+ assets → write the campaign manifest BEFORE generating
(api-workflow.md §4: per-asset role, model, prompt, seed, cost, qa_score, status).
Generate in parallel waves of 5-8 (rate limits), updating the manifest per asset. A
failed batch resumes from the manifest. Skip `done`, retry `failed` once, run
`pending`. Wall-clock for a wave = its slowest member.

## Output

Files-first, per the api-workflow.md conventions: assets under `creative-output/…`
(or the campaign's own tree), versioned names, ad assets named by matrix cell ID,
one line per asset appended to `./brand/assets.md`. Model, prompt, seed, cost and QA
score per asset live in the manifest, not in chat.

Delivery summary follows the standard contract:

1. `## <DELIVERABLE>` + one line of date and what the work is for
2. The assets, finished pieces first, each with its path, what it is, where it fits, and
   a one-line flaw only if one remains
3. One short **Sources and assumptions** note (10 lines max): total spend in one line,
   what the work rested on (the kit, or a site read to build one), what to confirm, and
   what was not made (prompt-only mode, no ffmpeg so thumbnails only)
4. `**Files saved:**` exact paths with (new)/(updated)
5. `**What's next:**` (below)

Ad sets: the ads plus a short test plan. If a creative brief came from another skill,
hand the `creative_delivery` block (api-workflow.md §5) to that skill; never show it in
the client-facing text.

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.

## What's next

- `/boring-marketing-content-atomizer`: cut the approved assets into platform-native posts (~10 min)
- `/boring-marketing-paid-ads`: if these were matrix cells, build the campaigns around them (~15 min)
- `/boring-marketing-direct-response-copy`: landing page or email copy to pair with the visuals (~15 min)
- `/boring-marketing-performance-review`: after the assets have run, map results back to cells and
  QA scores so the next round is smarter
