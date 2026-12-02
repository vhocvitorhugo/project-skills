---
name: martllm-media
description: "Generate images and videos through MartLLM's media API with live model discovery, a free price quote, a hard cost cap and bounded job polling."
category: media
risk: critical
source: self
source_type: self
date_added: "2026-11-28"
author: al-global-tech
tags: [martllm, image-generation, video-generation, media-api]
portable: true
tools:
- claude-code
- cursor
- gemini-cli
- codex-cli
- antigravity
---
## Portabilidade

Esta skill é **agnóstica de IDE**: funciona em qualquer agente que carregue `SKILL.md` (Claude Code, Cursor, Codex, Gemini CLI, Antigravity, etc.). Substitua placeholders como `<agent-skills-dir>`, `<agent-project-dir>` e `<context-agent>` pelos caminhos do **seu** workspace.



# MartLLM Media

## Overview

Use MartLLM's media API to generate an image or a video from a prompt, or a
video from a first-frame picture. MartLLM is one API key for image and video
models from many makers. This source-only skill describes model discovery,
schema reading, a free price quote, a capped paid request, bounded polling and
safe download; it does not bundle an SDK, executable or hosted runtime.

The distinction from other media skills is the quote step: every MartLLM media
request accepts `"validate": true`, which returns the exact price without
making or charging anything, and `max_cost`, which makes the paid request fail
at no charge if it could cost more.

## When to Use This Skill

- Use when the user explicitly asks to generate an image or video with MartLLM.
- Use when a workflow already has a `MARTLLM_API_KEY` and needs a picture or a
  short clip made from a prompt or a first frame.
- Use when the user wants the price of an image or video request before paying.
- Do not use this skill for chat or text completion; MartLLM serves those on
  `POST /v1/chat/completions` with a different contract.

## Preconditions

1. Confirm the user is authorized to send the prompt and any reference picture
   to a third-party service.
2. Explain that generation is paid and get approval for the quoted
   `max_cost_usd` ceiling before the paid request in step 4.
3. Require `MARTLLM_API_KEY` in the environment (keys are created at
   `https://martllm.com/dashboard/keys`). Never ask the user to paste it into
   chat, source files, command history or logs.
4. Confirm the output directory and whether the user wants an image or a video.
5. Requires `curl` and `jq`.

## API Contract

| Operation | Method and endpoint | Key |
| --- | --- | --- |
| List image models | `GET https://api.martllm.com/v1/models?type=image` | no |
| List video models | `GET https://api.martllm.com/v1/models?type=video` | no |
| Read one model's options | `GET https://api.martllm.com/v1/models/{id}` | no |
| Hold a reusable quote | `POST https://api.martllm.com/v1/quote` | yes |
| Quote or make an image | `POST https://api.martllm.com/v1/images/generations` | yes |
| Quote or start a video | `POST https://api.martllm.com/v1/video/generations` | yes |
| Poll a video job | `GET https://api.martllm.com/v1/video/generations/{id}` | yes |
| Ask to stop a video job | `DELETE https://api.martllm.com/v1/video/generations/{id}` | yes |
| Download a result | `GET https://api.martllm.com/v1/media/artifacts/{id}/{n}` | yes |

Each model entry has `id`, `available`, `endpoints`, `input_modalities`,
`pricing` and `nsfw`. `GET /v1/models/{id}` adds `parameters`, a JSON Schema
of the request (for example `aspect_ratio`, `resolution`, `duration_seconds`,
`image_url`). Send only fields that schema lists, with values it allows.

## Workflow

### 0. Create a Private Per-Run Workspace

Run the remaining snippets in the same shell session.

```bash
umask 077
mm_tmp_dir=$(mktemp -d "${TMPDIR:-/tmp}/martllm-media.XXXXXXXX") || exit 1
chmod 700 -- "$mm_tmp_dir"
trap 'rm -rf -- "$mm_tmp_dir"' EXIT
test -n "${MARTLLM_API_KEY:-}" || { echo "MARTLLM_API_KEY is not set" >&2; exit 1; }
```

### 1. Discover a Model

The catalog changes daily, so never write a model id from memory. List the
models that are available now (no key needed):

```bash
curl --fail --silent --show-error --connect-timeout 10 --max-time 60 \
  "https://api.martllm.com/v1/models?type=video" \
  --output "${mm_tmp_dir:?run workspace setup first}/models.json"

jq -r '.data[] | select(.available and (.nsfw | not))
  | [.id, (.input_modalities | join("+")), "\(.pricing.usd)/\(.pricing.unit)"] | @tsv' \
  "$mm_tmp_dir/models.json"
```

Use `type=image` for pictures. A video model whose `input_modalities` includes
`image` can start from a first frame. When the user names no model, the ids
`best-price:image`, `best-price:text-to-video` and `best-price:image-to-video`
pick the cheapest model that can take the request now; the quote in step 3
names the model that was picked.

Read the chosen model's options before building a request:

```bash
model_id="<id from the list>"
curl --fail --silent --show-error --connect-timeout 10 --max-time 60 \
  "https://api.martllm.com/v1/models/$model_id" \
  | jq '.parameters.properties, .pricing'
```

### 2. Build the Request Body

Build the body in a file so quoting is deterministic and the request can be
reviewed without exposing the key.

Video from a prompt:

```bash
jq -n --arg model "$model_id" \
  --arg prompt "A small paper boat crossing a calm pond, locked camera" \
  '{model: $model, prompt: $prompt, duration_seconds: 5}' \
  > "${mm_tmp_dir:?run workspace setup first}/request.json"
media_url="https://api.martllm.com/v1/video/generations"
```

Image from a prompt (`n` is 1 to 10):

```bash
jq -n --arg model "$model_id" \
  --arg prompt "A paper-cut city map in blue and white, clean editorial style" \
  '{model: $model, prompt: $prompt, n: 1}' \
  > "${mm_tmp_dir:?run workspace setup first}/request.json"
media_url="https://api.martllm.com/v1/images/generations"
```

For image to video, add `image_url` with a public `https://` link to the first
frame, and only if the model's schema lists it.

### 3. Get and Hold the Price (Free)

Send the same body with `"validate": true` for an uncharged preview, or use
`POST /v1/quote` when the user is ready to approve a price. A quote is free,
lasts 15 minutes and is consumed by one matching request. Its `quote_id`
prevents the price from moving between approval and submission.

```bash
jq '. + {validate: true}' "$mm_tmp_dir/request.json" > "$mm_tmp_dir/quote-request.json"

curl --silent --show-error --connect-timeout 10 --max-time 60 \
  --request POST "$media_url" \
  --header @- \
  --header "Content-Type: application/json" \
  --data @"$mm_tmp_dir/quote-request.json" \
  --output "$mm_tmp_dir/quote.json" <<EOF
Authorization: Bearer ${MARTLLM_API_KEY}
EOF

jq '{valid, id, quote_id, model, cost_usd, max_cost_usd, expires_at, defaults_applied, error}' "$mm_tmp_dir/quote.json"
```

Show the user the model, the settings (`defaults_applied` lists settings that
were filled in), `cost_usd` (the listed price) and `max_cost_usd` (the most the
request can be billed and the amount held). Show `expires_at`, and stop unless
the user approves that ceiling before the quote expires.

### 4. Submit One Paid Request

Pin the model and `quote_id` the quote named. Send `max_cost` equal to the
approved `max_cost_usd` as a second ceiling. Do not change the quoted model,
prompt, image or settings; a mismatch is refused as `quote_mismatch`.
For a video, send an `Idempotency-Key` and keep it: the same request sent again
with the same key within 24 hours returns the same job instead of a second one.
Image requests do not take a key; an image request that failed was not charged.

```bash
jq --slurpfile q "$mm_tmp_dir/quote.json" \
  '. + {model: $q[0].model, quote_id: $q[0].quote_id, max_cost: $q[0].max_cost_usd}' \
  "$mm_tmp_dir/request.json" > "$mm_tmp_dir/paid-request.json"
idem_args=()
case "$media_url" in
  */video/generations)
    idem_key=$(uuidgen 2>/dev/null || od -An -N16 -tx1 /dev/urandom | tr -d ' \n')
    idem_args=(--header "Idempotency-Key: $idem_key") ;;
esac

http_code=$(curl --silent --show-error --connect-timeout 10 --max-time 300 \
  --request POST "$media_url" \
  --header @- \
  --header "Content-Type: application/json" \
  "${idem_args[@]}" \
  --data @"$mm_tmp_dir/paid-request.json" \
  --output "$mm_tmp_dir/submit.json" --write-out '%{http_code}' <<EOF
Authorization: Bearer ${MARTLLM_API_KEY}
EOF
)
echo "$http_code"
```

- Image: HTTP 200 returns `data[].url` and `usage.cost_usd` (or
  `usage.cost_pending: true`). Go to step 6.
- Video: HTTP 202 returns `{"id": "<job id>", "status": "queued", ...}`.
  Report the job id and `poll_url`, then go to step 5.
- Any other code: show `jq -r .error.message "$mm_tmp_dir/submit.json"` and
  see Failure Handling. Do not resend a video with a new idempotency key.

### 5. Poll the Video Job with a Deadline

Poll every 10 seconds with a 15-minute wall-clock deadline. Statuses are
`queued`, `running`, `succeeded`, `failed`, `canceled` and `expired`.

```bash
job_id=$(jq -er '.id | select(type == "string" and length > 0)' \
  "${mm_tmp_dir:?run workspace setup first}/submit.json")
poll_url=$(jq -er '.poll_url | select(type == "string" and startswith("/v1/video/generations/"))' \
  "$mm_tmp_dir/submit.json")
deadline=$(( $(date +%s) + 900 ))
while :; do
  curl --silent --show-error --connect-timeout 10 --max-time 60 \
    "https://api.martllm.com$poll_url" \
    --header @- --output "$mm_tmp_dir/job.json" <<EOF
Authorization: Bearer ${MARTLLM_API_KEY}
EOF
  status=$(jq -r '.status // "unknown"' "$mm_tmp_dir/job.json")
  case "$status" in succeeded|failed|canceled|expired) break ;; esac
  [ "$(date +%s)" -ge "$deadline" ] && break
  sleep 10
done
echo "$status"
```

## Referências complementares

Material extenso em `references/extended.md` (carregar `[Sob demanda]`).
