# Conteúdo modularizado


## Output

Write `./campaigns/<business-slug>-first-screen/first-screen-check.md`, plus
`first-screen.png` and `full-page.png` beside it when a screenshot was taken. Append one
line to `./brand/assets.md` when a brand folder exists (never for a prospect). Then the
chat summary: header, the ranked list, **Files saved**, **What's next**.

Write the report for the owner, in plain words, with the screenshot first. Length: the
plan budget (about 1,200 to 2,500 words) is a ceiling, and five to seven items usually
need far less. **Fix first** carries item 1 in full and the table holds the rest in order,
so nothing is said twice. Sources and assumptions closes the report, 10 lines at most:
what the report rests on (page, date, screenshot or HTML), what was not checked, and what
the owner should confirm. A sample, for the sample business Hartline Plumbing, Dallas TX
(illustrative, not a real site):

```markdown
## FIRST SCREEN CHECK: hartlineplumbing.com (sample)
Nov 13, 2026 · the page the ad opens, /emergency-plumber-dallas, on a 390px phone

Attach the generated `first-screen.png` with the caption “First screen on a phone.”

**Fix first:** put "24/7" and "same-day" in the headline. The ad says "24/7 Emergency
Plumber, Same-Day" and the first screen says "Quality Plumbing Since 1998". A click that
doesn't see what the ad promised goes back to Google, and the click is still paid for.
New headline: "24/7 Emergency Plumber in Dallas. Same-Day Service." Ten minutes of work
on the page every paid click lands on.

**Then, in this order:**

| # | What a customer sees | Why it costs calls | Fix | Effort |
|---|---|---|---|---|
| 2 | The number is in the header as plain text | A caller who can't tap it rings the next result | Make it a tap-to-call link and add a call bar that stays on scroll | 15 min |
| 3 | 4.8 stars from 312 Google reviews, shown only in the footer | Their best proof never reaches the person choosing who to call | One line under the headline: "4.8 stars from 312 Google reviews" | 15 min |
| 4 | A chat bubble covers the call button after 3 seconds | The first thing they see is something to close | Move the bubble left or delay it until scroll | 5 min |
| 5 | The FAQ data says "$89-$149 per hour"; the owner quotes a flat price after seeing the job | A customer quoted differently feels baited, and AI answers can repeat the wrong price | Replace with the real pricing in words | 20 min |

**Sources and assumptions:**
- Based on a phone-size screenshot and the rendered page taken Nov 13, 2026, and the ad
  text the owner pasted.
- Not checked: the booking flow past the first step (needs a test booking).
- Confirm with the owner what they actually charge before changing the pricing text.
```

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.

## What's next

- `/boring-marketing-landing-page`: build the page each ad should open, with the promise in the headline
  and the call bar built in (~30 min)
- `/boring-marketing-reviews`: when the rating or the review count is the weak spot, fix the source
  before showing it off (~20 min)
- `/boring-marketing-google-ads-tracking`: once the page gets calls, make sure the ads count them (~30 min)
- `/boring-marketing-pitch-the-fix`: checking a prospect? Turn the fix-first item into a short email (~10 min)
