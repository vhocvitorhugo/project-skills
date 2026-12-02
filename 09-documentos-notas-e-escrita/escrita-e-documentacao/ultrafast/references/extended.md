# Conteúdo modularizado

### 4. Export

The format follows the output's extension; the settings are the same in
`ultrafast_export`, `uf export` flags (`--quality high`) and the HTTP API.

| want | settings |
|---|---|
| a quick look at the motion | `quality: "draft"` (no motion blur, fastest), often with `size: "720p"` |
| the deliverable | the defaults: H.264 MP4, `quality: "standard"` |
| an upload that gets re-encoded (YouTube, social) | `quality: "high"`, and `size: "4k"` when it should be 4K |
| a master for editing or archiving | `.mov` with `codec: "prores"` (`prores_profile: "hq"` by default), `quality: "master"` |
| a transparent overlay for an editor | `.mov`, `codec: "prores"`, `alpha: true` (ProRes 4444) |
| a transparent video for a web page | `.webm`, `alpha: true` (VP9) |
| compositing (Nuke, After Effects) | a PNG or EXR sequence: `out` a folder (`frames/`) or `frames/{frame:05}.exr`, `alpha: true`; the sound lands beside it as `audio.wav` |
| a GIF | `.gif` with `size: "480p"` and `fps: 15` (it gets large fast); `loops: 0` plays once |
| a smaller modern file | `codec: "hevc"`, or `codec: "av1"` (MP4 or WebM) |
| the sound alone | `.wav`, `.mp3`, `.m4a`, `.flac` or `.opus` |

- `size` (`720p`, `1080p`, `1440p`, `4k`, or `WxH` of the same shape) renders
  at that size, sharp; it is not an upscale. `720p` means the short side, so
  a vertical film stays vertical. `scale: 2` doubles it.
- `fps` changes the frame rate; the film plays at the same speed.
- Transparency needs a document without a full-frame background: drop the
  `bg` node (or make it transparent), and check a frame.
- Settings that don't go together (alpha in an MP4, ProRes in an MP4, a GIF
  at 60 fps) are refused before anything renders, with the fix in the
  message.
- Before a big render (4K, long, or a batch), estimate with the same
  settings, `ultrafast_estimate {"size": "4k", "quality": "high"}`, and tell
  the person the rendered minutes and GPU time.
- Export to new paths. Ask before replacing a file that already exists.

### 5. Verify and report

Report what you made: the file or link, size, duration and the review
result. Show a frame or the sheet when the person can see images. If you
kept a review finding, name it and say why. If check, review or export
failed, report the error and what you tried; don't describe a result you
have not rendered and looked at.

## Examples

A vertical promo from a short brief (illustrative, not a recorded run):

```text
User request: "Make a 9:16 promo for our Saturday pottery class: 'Learn the
wheel', first class free, 12 seats a class, with captions."
Inputs: the wording above; no footage; an MP4 for social.
Expected result: a document like assets/examples/vertical-promo.json (title
block, push transition to a stat block, karaoke captions, grain); check
reports no issues; a contact sheet was made and compared with the brief;
review with safe "social" reports no findings; film.mp4 exported with
quality "high"; the reply names the file, 1080x1920, 8 s, and the review
result.
```

The same loop on the command line:

```bash
uf new promo film.json                        # or start from assets/examples/
uf ops --markdown                             # the vocabulary; read the ops you use
uf check film.json                            # repeat until it reports no issues
uf sheet film.json --count 9 --out sheet.png  # look at it
uf review film.json --safe social             # fix every finding, review again
uf estimate film.json --size 1080p --quality high
uf export film.json film.mp4 --quality high
```

Changing an existing video. Request: "Change the title to 'Spin something
new' and add a lower third for Mira Chen, producer, that enters at 1 s and
is gone at 5 s." Apply this batch with `ultrafast_edit` or
`uf edit film.json edits.json`, then check, look and review again:

```json
[
  { "edit": "set_param", "node": "title", "param": "title", "value": "Spin something new" },
  { "edit": "add_layer", "id": "who", "node": { "op": "block",
    "params": { "kind": "lower_third", "name": "Mira Chen", "role": "Producer" },
    "timing": { "offset": 1, "in": 0, "out": 5 } } }
]
```

## Limitations

- Rendering, checking and review need ultrafast on a machine with a Metal
  (macOS, Apple silicon) or Vulkan GPU, or a connected ultrafast server.
  Without either, the skill can only write and explain documents.
- ProRes, AV1, VP9, GIF, image sequences and sound alone need ffmpeg, and so
  does every export on a GPU without Metal or NVENC.
- On a remote server, documents travel inline and media must be `asset://`
  ids or https URLs; local paths don't resolve there. `ultrafast_voiceover`
  is a local-server tool.
- ultrafast renders what the document describes, from the media it is
  given. It does not generate footage or imagery.
- A clean `check` and `review` mean no problems were detected, not that the
  video matches the brief: compare the frames with the request. A contact
  sheet samples moments; judge motion from a `draft` export when it matters.
- Long exports can outlast an MCP client's default tool timeout; raise it as
  [references/setup.md](references/setup.md) describes.
- Op params belong to the installed engine version and this skill does not
  list them all: read them from `ultrafast_ops` or `uf ops --markdown`.

## Safety and side effects

- **Writes.** Documents and edit results (`.json`), frames and contact
  sheets (`.png`), exports (video, GIF, image-sequence folders with an
  `audio.wav`, sound files), one file per row for a batch, and voiceover WAV
  and word-timing files, in the working directory or the paths given.
  Downloaded fonts go to a per-user cache (`~/.cache/ultrafast/` on Linux,
  `~/Library/Caches/ultrafast/` on macOS). Use new output paths and ask
  before replacing existing files.
- **Compute.** Renders and exports run on this machine's GPU and can take a
  while. Estimate first and quote it before a 4K, long or batch render.
- **Network and data.** The CLI and the local MCP server render on this
  machine and upload nothing: documents, media and exports stay local, and
  no account is needed. The engine does download: a Google Font the first
  time a document names a family that isn't installed (cached afterwards),
  and the Noto Color Emoji font once when text has emoji and the machine has
  no bitmap colour emoji font; `ULTRAFAST_OFFLINE=1` turns font downloads
  off. Builds without a
  bundled Slang shader compiler fetch the pinned Slang release from GitHub
  once (checked against its sha256; `ULTRAFAST_SLANG_FETCH=0` turns it off).
  Installing ultrafast or ffmpeg downloads from crates.io, Homebrew or GHCR.
- **Remote server (optional).** With a remote ultrafast server, the
  document, uploaded media and exports are on that server, under its
  operator's terms and costs. It authenticates with an API key: keep it in
  an environment variable or the client's secret store (setup.md uses
  `ULTRAFAST_API_KEY`), never in a document, the chat or a tracked file.
  ultrafast Cloud (`https://mcp.ultrafast.mov`) is not open yet.
- **Agent configuration.** Adding the MCP server or installing the engine
  changes the person's setup; do it when they ask or agree.
- **Media rights.** Use footage, music, voices and likenesses the person
  has the right to use.
- The risk label is `critical` because the skill writes files and runs
  renders. An export to an existing path replaces that file; apart from
  that it deletes nothing, publishes nothing, and sends nothing off the
  machine unless a remote server is configured.

## Sources and related skills

- Source: https://github.com/ultrafastmov/ultrafast, `skills/ultrafast/`
  at tag v0.2.0 (`b5a8c0ee91b8fcfc0e7cea89bcbe1906ee932edf`), licensed
  Apache-2.0 OR MIT; both texts are in [LICENSE](LICENSE). Adapted for this
  catalog: the sections follow the catalog template, `examples/` moved to
  `assets/examples/`, and setup.md's "add this skill" commands became a
  note about this copy.
- Documentation: https://ultrafast.mov/docs/. JSON Schema:
  https://ultrafast.mov/schema/v1.json (`uf schema` prints it).
- Bundled:
  [references/document.md](references/document.md) (the document format in
  full), [references/recipes.md](references/recipes.md) (patterns that
  passed check and review: vertical promo, captions over footage, explainer
  with a chart, beat cuts, voiceover, batches),
  [references/setup.md](references/setup.md) (install `uf` and connect
  Claude Code, Claude Desktop, Codex, Cursor, Gemini CLI or a remote
  server) and [assets/examples/](assets/examples/) (two whole documents to
  start from).
- Related skills: `hyperframes`, `hyperframes-cli` and
  `hyperframes-registry` (HTML compositions rendered in a browser);
  `remotion`, `remotion-create`, `remotion-render`, `remotion-captions` and
  `remotion-best-practices` (React and Remotion); `remotion-to-hyperframes`.
