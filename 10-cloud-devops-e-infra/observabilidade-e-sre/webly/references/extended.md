# Conteúdo modularizado

   each file's link, the `folderUrl` and the `zipUrl`. A `--folder` name gets
   a random suffix (`demobowling-3f9a2c1b5e7d90a1c2b4`) so the link can't be guessed: share
   the printed links, never one you built from the name. A folder keeps its
   subfolders and hidden files (`src/main.cpp`, `.gitignore`); only `.DS_Store` is left out. Over 500 files it uploads them as one zip archive, served as a folder. Every
   run is a new folder with its own links, so there is no limit on links: only
   500 MiB in total per machine, **the website included** (`status` shows
   `storage.usedBytes` of `limitBytes`), 100 MiB per file. Sharing files works
   whether or not this machine already has a website and never touches it. The
   links work for 24 hours and must be claimed within those 24 hours
   (**Keep the site**, which keeps the website and the files together) or the
   files are deleted; sharing again after that starts a new 24 hours.
3. Signed in (MCP): `create_website` with `kind: "storage"` once, then
   `begin_object_upload` with each file's name and exact byte size, run each
   returned `command` after setting `FILE=./path;` (an inline `FILE=… command`
   doesn't work: the shell expands `$FILE` first), then
   `finalize_object_upload`. To keep a folder's structure, name each file by
   its path inside it (`src/main.cpp`) and include hidden files (`.gitignore`, `.idea/…`); never flatten a folder or drop its hidden files. More than 1000 files: call `begin_object_upload` again with the `folder` the first call returned. Free keeps files up to 7 days (1 GB, 100 MB per
   file); Hobby and Pro can keep them forever (50 / 200 GB, 2 GB per file).
   Never put file bytes in a tool call.

Only images, video, audio, PDF and plain text open in the browser; anything
else downloads. Tell the person when the links stop working (`expiresAt`).

Managing shared files over MCP (the dashboard's Files page does the same):

- `list_objects` lists files with their `folder` and `folderLabel`.
- `rename_object` / `label_folder` change only the name shown; links stay the
  same, so they are always safe.
- `move_object` moves a file into another folder (or, with no folder, gives it
  a link of its own). **Its link changes and the old one stops working**: say
  so first, then share the new `url`.
- `delete_object` / `delete_folder` delete for good. Confirm first.
- **Passwords (Hobby and Pro), only when the person asks.** `set_folder_password`
  (or `password` on `begin_object_upload`) protects a folder link, its files,
  subfolders and zip; `set_website_password` protects a whole site on every
  address, draft included. Webly keeps only a hash, so tell the person the
  password with the link; `null` removes it. On `402 plan_required`, give them
  `details.upgradeUrl`.
- `email_link` emails a folder or file link (or a site's published or draft link) to
  up to 10 people with an optional plain-text message (Hobby and Pro). Webly
  builds the link; confirm the recipients with the person first. For a
  protected link, pass `password` only if the person wants it in the email.
- **Big folders (more than 500 files): upload one zip as an archive.** Zip the
  folder (paths inside the zip become the folder's paths), then
  `begin_object_upload` with that single file and `archive: true`, run its
  `command`, `finalize_object_upload`. The folder link, subfolder pages, every
  file's link and *Download all* work as for any folder, served from inside the
  zip without unpacking (*Download all* is the zip itself). `list_objects` shows
  it as one item with `archive: { files }`; `list_archive_entries` lists the
  files and their links. An archive folder is read-only: no more files go in,
  and its files can't be renamed, moved or deleted one by one (delete the
  folder instead). Zips must use stored or deflate entries, without encryption.
- If an upload is interrupted (dropped connection, a part that keeps failing),
  `resume_object_upload` returns what already landed and URLs for only the
  missing parts; run those, then `finalize_object_upload`. Do it within the
  hour: unfinished uploads are cleared after an hour with no activity.
- `list_uploads_in_progress` shows unfinished uploads and their progress;
  `clear_uploads_in_progress` cancels them to free the in-flight allowance
  (Free 1 GB, Hobby 5 GB, Pro 10 GB). Ask first.
- Starting the same file over and over is limited (5 quickly, then 5 an hour,
  `429 upload_retries`): resume instead of starting again.
- `get_billing` shows `storage.used` (finished files, including site assets)
  and `storage.uploading` against their limits, like the dashboard's bar.

Site assets (photos and files a website uses, not storage files): their `url`
is served through the site, `/_webly/img/{assetId}`; use that path in pages.
`delete_asset` archives (the link keeps working and it still counts toward
storage); `delete_asset` with `permanent: true` deletes it for good and frees
the space, and pages that still use it break, so confirm first.

### What to tell the person

Put the URL on a line by itself, with nothing after it, so it stays clickable.
Then the deadlines, from the JSON, in their time zone if you know it:

> Your site is live:
>
> https://anon-….webly.site/
>
> It stays online for 24 hours (until {liveUntil}) and I can keep changing it
> until then. To keep it for good, sign in to Webly and claim it before
> {claimUntil}; after that it's deleted. Want me to set that up now?

Offer the claim once per site, not after every edit. Never show the token or
the contents of `~/.webly/`.

### Errors (`details.reason`)

| Reason | Means | Do |
|---|---|---|
| `site_already_created` | This token already has a site | `webly deploy` updates it; use `replace` only for a new URL |
| `edit_window_closed` (410) | 24 hours are up; offline but claimable | **Keep the site** |
| `build_failed` (400) | A swap's new site didn't build; the old one is untouched | Fix the files, retry |
| `network_limit` (409) | 50 live anonymous sites on this network | Wait `details.retryAfterSeconds`, or sign in |
| `credential_consumed` / `credential_expired` | Token is dead (claimed, or past 7 days) | The helper already deleted it; the next deploy starts fresh |
| `invite_only` (503) | Anonymous publishing is switched off | Sign in instead |
| HTTP 429 | Rate limited | Wait for `Retry-After` |
| `anonymous_storage_limit` (413) | The 500 MiB (website and files together) is used up | Claim (**Keep the site**) to get a free account's 1 GB |
| HTTP 413 | Over a size limit | Trim files, or sign in |

## Keep the site: sign in and claim

Run this when the person wants to keep the site, make an account or sign in, or
when `next.actions` is only `["claim"]`. Say what will happen: a browser page
opens, they sign in (Google) and approve access, and the site moves into their
own workspace.

1. **Register the MCP server** for this host, at user scope so it survives new
   sessions and other folders:
   - Claude Code: `webly connect claude` (installs the Webly plugin, or falls
     back to `claude mcp add --scope user`).
   - Codex: `webly connect codex`.
   - Other hosts: follow https://webly.ai/agent.md, Phase 2.
   - **No browser here** (a phone or hosted assistant such as Muse): if your
     app has its own connector screen, have the person add
     `https://api.webly.ai/v1/mcp` there and sign in through it. If it only
     takes an API key: they open **Connect agent** in the dashboard and paste
     its prompt; you open its `/connect/<code>` link and the answer contains
     your key, once: save it in your secure credentials, never the chat
     (agent.md, Phase 3b). Expired? Give them the renew link it returns. To claim without a
     browser, print `webly claim-link` (no `--open`) for them to open on their
     phone: keys can't claim.
   `connect` also records `pending: claim`, so the claim is finished by
   whichever session loads the tools first. Its `next` field says what to do.
2. **Use MCP if it's already callable; otherwise claim in the browser now.**
   Check whether a Webly `create_claim_code` tool is callable in this
   session (search deferred tools). If yes, go to step 4. If not (the usual
   case right after a first `connect`), **don't ask the person to reload or
   restart**. Run `webly claim-link --open` straight away. It opens
   `app.webly.ai/claim` with the token in the URL fragment (never sent to a
   server, never printed). Ask them to sign in and click **Claim website**. If the
   page shows the wrong Google account, **Not you? Use a different account**
   switches it.
   Opening the page or signing in alone does not claim the site. API keys
   cannot claim; don't retry a missing tool or replace their MCP config.
3. **Confirm the browser claim.** After they say they're done, run
   `webly doctor`: only `siteError.reason: credential_consumed` confirms the
   token was claimed (doctor removes the spent token and clears pending). If
   it is still unclaimed, the browser was closed, or status is unavailable,
   keep the token and pending step so they can retry. Never run `forget`
   merely because the browser opened. MCP loads by itself next session
   (Codex: `codex mcp login webly` first). Stop here; steps 4-5 are the MCP
   path.
4. **When the tools are loaded:**
   - Claude Code: call the server's `authenticate` tool
     (`mcp__plugin_webly_webly__authenticate` or `mcp__webly__authenticate`;
     load it with tool search if it's deferred). It returns an authorization
     URL. Open it for them (`open "<url>"` on macOS, `xdg-open` on Linux,
     `start` on Windows) and print it as a fallback. The callback completes by
     itself.
   - Other hosts: call `whoami`; the 401 starts the host's own sign-in.
   - First they choose where you can work: **All my workspaces** (the
     default; tell them to keep it unless they want you limited to one) or a
     single workspace. Either way you get only what their role allows in each.
   - The consent page offers `webly:content`, `webly:edit` and `webly:admin`
     and defaults to `webly:admin`, which creating sites needs. Tell them to
     keep it unless they only want you editing existing sites (`webly:edit`).
5. **Claim:** call `create_claim_code`, then run `webly claim <code>`. The
   helper sends the code and the saved token to Webly itself, so you never
   read the token, and on success it deletes the token and the pending step.
   Tell them which site moved and give the printed `dashboardUrl`. A retry by
   the same person is safe (`alreadyClaimed: true`). The code lasts 10
   minutes; get a new one if it expired (`claim_code_invalid`).

After the claim: with billing off, or on a paid plan with a free slot, the site
is permanent. On the Free plan with billing on it's *held*: editable until the
original 24-hour mark, then offline until they upgrade (`402 claim_held`). Say
which one the response shows (`website.claimHeld`); don't promise permanence.

## Working over MCP (signed in)

Call `whoami` and `list_websites` first, and continue an existing site (the
folder's linked one, if `doctor` shows a link) rather than creating a second
one. After `create_website` for a project on disk, run `webly link
<websiteId>` in the project folder so later sessions find it.

Read [references/mcp-and-domains.md](references/mcp-and-domains.md) for the full signed-in MCP workflow: workspaces, REST without MCP, editing/deploying static and React sites, `check_head` quality gate, `publish_website` approval rules, vanity namespaces, forms, git access, duplicating/moving sites, and custom domain DNS setup.

## Rules

- The token is a secret that proves ownership. Never print it, log it, commit
  it, or put it in a URL other than through `webly claim-link`.
- Only state URLs, sites and counts that a command or tool actually returned.
- Don't set up MCP for someone who only wants a quick link; offer it when they
  want to keep or grow the site.
- One anonymous site per machine. If they want a second site kept, claim the
  first, then create the second over MCP and `webly link` it.
- A folder belongs to the site in its `.webly/project.json`. Never deploy it
  to, or claim, a different site unless the person asks.
