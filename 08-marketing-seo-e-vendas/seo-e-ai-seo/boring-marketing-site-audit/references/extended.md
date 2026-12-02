# Conteúdo modularizado

## SITE AUDIT: hartlineplumbing.com (sample)
Nov 16, 2026 · 184 pages crawled, for getting found on Google and in AI answers

**Fix first:** the water heater pages tell Google not to index them. All 6 pages under
/water-heaters/ carry `noindex` (for example /water-heaters/tankless-installation/), and 4
of them are in the sitemap. They are the services you advertise most, so they can't rank
or be cited until this changes. Fix: untick "hide from search engines" on those pages in
the SEO plugin, then ask Google to recrawl them in Search Console. About 15 minutes.

**Then, in this order:**

1. **ChatGPT's and Perplexity's search crawlers are blocked.** robots.txt has
   `User-agent: OAI-SearchBot` / `Disallow: /` and the same for PerplexityBot, so the site
   can't be cited in their answers. Pages: the whole site. Fix: delete those two groups;
   keep GPTBot blocked if you don't want AI training. 5 minutes.
2. **The "Book online" link in the menu is broken.** It points at /book-now/, which
   returns 404, on all 184 pages. Fix: point the menu at /schedule/. 5 minutes.
3. **Twelve town pages are near copies.** /plumber-plano/ and /plumber-allen/ differ only
   in the town name (12 pages, e.g. /plumber-frisco/). Fix: add jobs done there, local
   details and photos, or merge them into one service-area page. An hour per page.
4. **Phones wait on the homepage.** Real visitors on phones see the main image after
   about 4.6 seconds (Google's good mark is 2.5). Fix: compress and resize the hero photo
   and stop loading the chat widget before the page. Half a day for a developer.

**Also worth doing:** add a self-referencing canonical to the 40 pages without one; add
alt text to the gallery photos; add business markup (name, phone, address) to the
homepage.

**Checked and fine:** HTTPS and redirects, robots.txt for Google, sitemap format, no
server errors, titles present and unique, mobile viewport on every page.

**Sources and assumptions:**
- Crawled 184 of ~210 URLs on Nov 16, 2026 (the crawl stops at 200 pages), plus 150
  internal link checks; PageSpeed real-visitor data for the homepage, lab data for two
  service pages.
- The CDN check sends the crawlers' names from this machine, not from their own networks;
  it found no blocks.
- Not checked: which pages Google has indexed (needs Search Console access).
```

For a re-audit, open with **What changed since <date>** (resolved, new, still open,
from `changes` in the findings file), then the current fix list. Each run crawls within
its own page limit, so a page seen in only one run may just have been outside the other
run's sample. Say so instead of calling it new or gone.

## Output

Write `site-audit.md` (the report) into the run's folder,
`./campaigns/site-audit-<domain>-<YYYY-MM-DD>/`, beside the script's `findings.json` and
`pages.jsonl`, and `notes.md` for the
working record: the examples you verified by hand, findings merged or left out and why,
raw Core Web Vitals, and anything the user should forward to a developer. Append one line
to `./brand/assets.md` when a brand folder exists (never for a prospect). Then the chat
summary: header, the fix list, **Files saved**, **What's next**.

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.

## What's next

- `/boring-marketing-ai-search`: now that crawlers can reach the site, check whether ChatGPT, Perplexity
  and Google's AI actually name and cite the business (~20 min)
- `/boring-marketing-keyword-research`: when the pages are sound but nothing ranks, find what the site
  should be ranking for (~15 min)
- `/boring-marketing-local-seo-plan`: for a local business, decide which service and town pages to build,
  merge or drop (~30 min)
- `/boring-marketing-first-screen-check`: see the money pages the way a customer does on a phone (~10 min)
