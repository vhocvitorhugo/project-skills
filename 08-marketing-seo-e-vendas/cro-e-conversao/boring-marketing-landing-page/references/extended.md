# Conteúdo modularizado

  call: the number and the proof, nothing else in the way.
- **One primary action, one quieter second path.** This deviates from the one-action rule
  on purpose: local visitors split between people who can talk now and people at work
  who can't. The second path is a smaller button or a text link, never a competing offer.
- **What the next page assumes.** After a form, the visitor assumes someone will get back
  to them and is probably still comparing. The thank-you page says when they'll hear back
  ("within 15 minutes, 7am to 7pm"), shows the number to call now, and stops. A form
  answered an hour later has often already called someone else; `/boring-marketing-speed-to-lead` sets up
  the follow-up.

**The local first-screen checklist** (check in a 390px phone screenshot before shipping;
`/boring-marketing-first-screen-check` runs the full version on any live page):

1. The ad's or search's promise, in the same words, in the headline or right under it.
2. The service and the area in plain words ("Emergency Plumber in Dallas").
3. The number visible and one tap to call, plus a call bar that stays on scroll.
4. The strongest true proof in one line: star rating with review count and source,
   years, licensed and insured.
5. The second path (booking or a short form) reachable from the first screen.
6. A reason to call today: availability, response time or an offer that's real.
7. Nothing covering it: no popup, chat bubble or offer bar over the number or headline.
8. Fast on a phone: the hero image sized for phones, no background video.

## BUILD

**Load `references/landing-page-build.md`** and follow it: it is the build standard.
What it produces, in brief:

- **Single-file HTML by default** (inline CSS, no framework, opens from `file://`,
  deploys anywhere), or a **Next.js page component** when the project's `package.json`
  has a `next` dependency, styled the way the project already styles things.
- Copy mapped 1:1 onto the architecture's section plan, verbatim, never re-drafted
  during the build. A section that reads weak mid-build goes back through
  /boring-marketing-direct-response-copy's gate; it doesn't get quietly rewritten in HTML.
- Design tokens from `./brand/creative-kit.md` when present; tasteful neutral defaults
  otherwise.
- **A/B variant routes** when two approved copy variants exist: `?v=a|b` with
  localStorage-sticky assignment (HTML) or `/a` `/b` static routes (Next.js), plus
  marked `// ANALYTICS:` stubs showing exactly where to wire pageview and CTA-click
  events. The page emits no tracking until the user wires them. Say so.
- Meta/OG tags and FAQ JSON-LD from the copy (its remaining value is LLM parseability,
  which serves the AI-reader layer the copy was written for).

## SHIP

1. **Verify before handoff:**
   - Diff the rendered page text against the approved copy file: headline, subhead,
     price, CTA labels, friction reducers must match verbatim. Builds drift; the diff
     catches it. A mismatch is a build bug: fix the build, never the copy.
   - Both variants render (`?v=a` / `?v=b` or the `/a` `/b` routes).
   - The built hero passes the 5-second test at 375px width.
   - Promise match: when the page takes ad traffic, the ad's promise from
     `architecture.md` appears word for word on the first screen.
   - Local pages: the local first-screen checklist passes in a phone screenshot.
   - Section count, form fields, and exit links match `architecture.md`'s friction
     budget.
   Run these checks silently. Fix and recheck (about 2 passes usually settles it), show
   only the passing page, and put anything still off in one line in the note.
2. **Deploy (optional):** if the Vercel CLI is available or the project is already
   Vercel-linked, offer a preview deploy (preview by default; production only on an
   explicit ask). Otherwise hand off hosting-agnostic: a single HTML file deploys to
   any static host unchanged.
3. **Handoff notes** (the client uses these): the page path and how to open it, the
   one-line retheme instruction (`:root` tokens), where the two analytics stubs live, and
   the A/B sample-honesty rule: under ~1,000 visitors/week, only big-swing variants
   produce readable results.

## TEARDOWN: score a live page

For "my page isn't converting" with a URL. This is the conversion-audit capability:
the Architecture principles above are the rubric, applied to someone else's decisions.

1. **Scrape the page** (web-scrape capability). Capture the full text in section order,
   form fields, nav/footer links, CTAs and their labels, meta title/description. If
   nothing can fetch it, ask for a paste and say plainly the audit covers copy and
   structure but not rendering. Say which it was once, in plain words, in the note
   ("Read the live page on {date}" or "Worked from pasted copy"). Keep the captured
   evidence in `notes.md`.
2. **Establish the page job.** Ask where the traffic comes from if not stated:
   a "failing" page is often the wrong page job for its traffic, and that finding
   outranks every section-level fix. If you infer instead of asking, say so.
3. **Score, section by section:**
   - Above-the-fold 5-second test: what is it, who's it for, what do I do (can a stranger answer all three?)
   - Promise match, when the page takes ad traffic: get the ad's text (the user, the ad
     account, or Google's Ads Transparency Center by advertiser name) and check the
     first screen for its exact words. A miss here ranks with a wrong headline.
   - Local pages: the local first-screen checklist, on a phone screenshot when one can
     be taken (or hand the live page to `/boring-marketing-first-screen-check`).
   - Per section: which job is it doing, is it one job, does it match the page job's
     keep/cut table, is the proof adjacent to its claim?
   - Friction count: fields, steps, competing CTAs, exit links, against what the page
     job actually requires.
   - Copy quality: load `${CLAUDE_SKILL_DIR}/../boring-marketing-direct-response-copy/references/calibration-anchors.md`
     (If that sibling skill isn't installed, score without anchors and say so in the note.)
     and score the page copy on that skill's 7 dimensions. Don't re-derive the rubric;
     it's theirs. The scores are a lens: report only the weak lines and what they should
     become, inside the ranked plan.
4. **Write the prioritized rewrite plan** to `./campaigns/{name}/teardown.md`, ranked
   by leverage, not by page order: message hierarchy first (a wrong headline caps every
   other fix), then section selection (cut/add/reorder), then proof placement, then
   friction, then copy-line polish. Each item: what to change, why (which principle),
   and what it should become. End by offering BUILD FROM COPY (or FULL BUILD if the
   copy itself scored badly) to execute the plan.

## Output

```
./campaigns/{name}/
├── landing-page.md      # approved copy (produced via /boring-marketing-direct-response-copy's method)
├── architecture.md      # page job, section plan, friction budget, cuts + reasons
├── page/                # index.html (or Next.js files) + variants
├── teardown.md          # TEARDOWN mode: the ranked rewrite plan
└── notes.md             # working file: what was captured, per-section evidence, check results
```

Files first, summary second, per `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/output-format.md`. Append one line per asset
to `./brand/assets.md`.

**What the client reads in chat.** The header, then the work: for a built page, what
shipped, how to open or deploy it, the retheme line and the analytics note; for a teardown,
the ranked plan. Architecture, friction counts and diff results stay in the saved files.
Then one Sources and assumptions note (10 lines max). Page copy runs about 800 to 1,500
words; a teardown plan about 1,200 to 2,500.

**What's next** (pick 2-4, tailored):
- After a shipped page → `/boring-marketing-paid-ads` to drive traffic to it (~15 min); `/boring-marketing-creative` for
  the hero and proof image placeholders the build marked (~15 min)
- Once traffic flows → `/boring-marketing-performance-review` to read variant results and write them to
  learnings (that's what makes the next page smarter)
- If the offer feels thin during architecture → `/boring-marketing-lead-magnet` to build the sweetener
  the opt-in needs (~20 min)
- After a teardown → BUILD FROM COPY here to execute the rewrite plan
- Local pages: `/boring-marketing-first-screen-check` on the live page once it ships (~10 min);
  `/boring-marketing-google-ads-tracking` so the ads count the calls and forms it produces (~30 min);
  `/boring-marketing-speed-to-lead` so form leads get a reply in minutes (~20 min)

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.
