# Conteúdo modularizado

cp ${CLAUDE_SKILL_DIR}/scripts/campaign.example.json ./campaigns/<name>/meta-campaign.json
node ${CLAUDE_SKILL_DIR}/scripts/campaign.mjs --config ./campaigns/<name>/meta-campaign.json          # check, no writes
node ${CLAUDE_SKILL_DIR}/scripts/campaign.mjs --config ./campaigns/<name>/meta-campaign.json --apply  # creates PAUSED
```

Keep filled-in configs out of version control; they carry account IDs.

## 6. What only the browser can do

Some required steps have no API: creating the system user and its grants, publishing the
app, connecting Instagram, **opting out of Advantage+ creative enhancements**, **checking ad
previews per placement**, Test Events, turning off automatic event detection, and adding a
payment method.

Two of these are load-bearing and routinely skipped. Advantage+ creative enhancements
auto-crop images and overlay text; the API field is deprecated and its replacement moves,
so set it in Ads Manager, then confirm by reading `degrees_of_freedom_spec` on the creative
(you want `advantage_plus_creative: OPT_OUT`). Ad previews render every placement for real,
which is what catches creative that survives a full-size render and dies in feed.
`references/browser.md` has deep links and how an agent should drive this UI.

## 7. Conversion tracking that is proven

**Both paths, one event ID.** The browser pixel and the server Conversions API send the
same `event_id` and `event_name`; Meta keeps one. The server path survives ad blockers,
which drop the browser path for a large share of visitors, so it isn't optional. The
browser must forward what the server can't know: the event ID, the page URL, and the
`_fbp` and `_fbc` first-party cookies. A server on another host never sees them otherwise.

**Make the server report its own result.** A Conversions API call must never fail the
form submission, which means it can rot silently. Return the outcome in the response
(`meta_capi: "sent:1"` or `"failed:<reason>"`) so one `curl` proves the server path alone.

**Turn off automatic event detection** in the pixel settings. It invents events such as
`Subscribe` from ordinary form use, which then pollute optimization. Automatic Advanced
Matching is a different setting that improves matching; leave it on.

**A Content-Security-Policy can silently kill it all.** `script-src` must allow
`connect.facebook.net`; `connect-src` must allow `www.facebook.com` and
`connect.facebook.net`; `frame-src` must allow `www.facebook.com`. A blocked library
leaves `fbq` as the inline stub, which queues events and sends nothing, forever. Paste
`scripts/verify-tracking.js` into the console on the deployed site: `fbq.callMethod`
being a function means the real library loaded. `fbq.loaded` and `fbq.version` are set by
the stub and prove nothing.

## 8. Creative: the crop-safe zone

A 1080x1920 asset is cropped for feed placements. 4:5 removes about 285px from each end;
1:1 removes about 420px from each end. Anything near the top or bottom is destroyed in
the placements where most impressions land. **Keep every critical element inside y 420 to
1500,** stacked as one block, so the identifier, the message and the call to action survive
any crop. Simulate the crops rather than trusting the full-size render, then check the Ads
Manager previews. `references/creative.md` has the crop script, what makes creative look
native rather than designed, and the auto-fit rule for caption boxes.

## 9. After launch

- **Reading results:** conversions sit in the `actions` array of the insights response
  under names like `offsite_conversion.fct.lead`, not as a top-level field.
- **Attributed is not caused.** Meta counts what it can match to a click or a view inside
  its attribution window, including people who would have converted anyway. Before scaling
  on Meta's count, compare against the phone log or the order system
  (`/boring-marketing-ads-incrementality-check`).
- **Iterating creative:** creatives can't be edited. Delete and recreate the ads (the
  script's `--replace-ads <adset_id> --apply`; without `--apply` it only lists what it would delete). Deleting ads keeps the ad set's learning; deleting
  the ad set resets it.
- **Kill, scale or iterate** decisions per cell belong to `/boring-marketing-paid-ads` results review.

## Launch checklist

Work through it silently. The launch file lists only what is still open.

- [ ] Preflight passes: token, scopes, ad account active, payment method, Page, pixel last
      fired, Instagram connected; app is Live
- [ ] Special Ad Category decided and set (immutable after creation)
- [ ] Copy checked against the category's content rules; guards pass
- [ ] Creative critical content inside y 420 to 1500; crops simulated
- [ ] Created PAUSED; previews checked per placement; Advantage+ creative enhancements off
- [ ] `fbq.callMethod` is a function on the deployed site
- [ ] Conversion event shows **Processed** in Test Events
- [ ] Server path confirmed `sent:N` through its own response
- [ ] Test leads deleted from the CRM or database
- [ ] A person turned the campaign on, and the log says who and when
- [ ] Token rotated if it appeared in any transcript, log or screenshot

## Output

Write `./campaigns/<name>/meta-launch.md`:

1. `## META LAUNCH: <campaign>` and one line: the date and what the launch is for.
2. **What exists,** all PAUSED: campaign, ad set and ads by name, budget, category,
   optimization event, placements.
3. **Open items,** in order, with who owns each and who turned it on, when.
4. **Proof,** a few lines: previews checked per placement, Test Events status, the
   server's own send result, the CSP check on the deployed URL.
5. **Sources and assumptions,** one short note: what was checked live and what is
   config only. With no token, say so in one line (nothing was created; this is the
   config and the checklist). A placeholder pixel ID or domain is one line saying it
   is missing; never run a check against it.

Preflight output, object IDs and request detail go in `./campaigns/<name>/notes.md`.
Saved, not pasted. No script paths or commands in the launch file.

Append one line to `./brand/assets.md`.

**What's next:**
- `/boring-marketing-paid-ads`: the copy, the test matrix and the kill or scale read once results arrive
  (~20 min)
- `/boring-marketing-creative`: ad images and short videos built inside the crop-safe band (~20 min)
- `/boring-marketing-ads-incrementality-check`: before scaling on Meta's own count (~20 min to plan)
- `/boring-marketing-speed-to-lead`: form leads need a callback within minutes to be worth the spend
  (~20 min)

## When the user edits your work

Apply the edit, then make it stick: save a gold case to `./brand/gold/<this skill>/` and
one to three yes/no checks to `./brand/checks.md`, and confirm in one line. Before handing
over any work, answer the checks the context block loaded, silently, and fix every no.
How: `${CLAUDE_SKILL_DIR}/../boring-marketing-start-here/references/taste-loop.md`.
