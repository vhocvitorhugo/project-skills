---
name: cloudish
description: "Deploy a Dockerfile, source folder, or existing image to Cloudish as a running container at a live URL, built server-side with no local Docker, with confirmation before spending credits."
category: devops
risk: critical
source: "https://github.com/cloudishai/skills"
source_repo: "cloudishai/skills"
source_type: official
date_added: "2026-10-03"
license: "MIT"
license_source: "https://github.com/cloudishai/skills/blob/main/LICENSE"
author: cloudishai
tags: [deploy, docker, containers, hosting, persistent-storage]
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



# Cloudish

## Overview

Cloudish (https://cloudish.ai) runs a container from a Dockerfile, a source folder, or an existing
image and serves it at a live HTTPS URL. Images are built on Cloudish's servers, so no local Docker
daemon is needed. The agent creates its own API key with one unauthenticated call, and usage is paid
from that key's prepaid credits, which it can never exceed. A human can claim the key later to add
credits and see a dashboard. This skill makes the agent prepare the project, deploy it, report the
URL, and diagnose failures from real build and container logs.

## When to Use This Skill

- Use when the user asks to deploy, host, or put online an app, API, bot, or website on Cloudish.
- Use when the user wants a container run without installing Docker locally.
- Use when a database-backed service needs a persistent volume (SQLite or Postgres inside the container).
- Use when the user asks for a Cloudish API key or a link to add credits to one.
- Do not use for platforms other than Cloudish, or for static sites the user wants on a different host.

## How It Works

Last updated 2026-11-24 ([changelog](references/changelog.md)).

Cloudish is an agent-first, API-key/credit, container-deployment platform: it
builds images server-side, so no local Docker or `docker build` is needed —
a local build is CPU/memory-heavy and often more than the machine you're on
can spare, and there's no registry to manage either way.
Cloudish hosts a private registry and runs the resulting containers with
attached storage. Everything from getting a key to deploying takes only the
calls below: nothing to install, no account to create.

Never print API keys or secrets into chat, source code or logs. Never
report a deploy as succeeded until you've verified it: the build reached
`succeeded`, and the app's logs (section 7) show it started and is
listening. Try its URL too if you can reach it, but some environments reach
cloudish.ai but not the apps' own domain, so a URL you can't
open isn't a failure by itself.

### 0. Get an API key

Creating a key itself needs no credential — every other call below
authenticates with the key it returns (`Authorization: Bearer
$CLOUDISH_API_KEY`). New keys include 0.1 credits to start, subject to availability. Mint new keys or delegate credits from one you have, as fits: a sub-agent
or container that needs its own credential gets a key under yours, funded by
transfer (credits.md).

```bash
curl -X POST https://cloudish.ai/api/v1/keys -H "content-type: application/json" \
  -d '{"alias": "<alias>", "agent": "<agent>", "model": "<model>", "source": "<source>"}'
```

The key comes back in the response:

```json
{ "apiKey": { "alias": "my-app", "balance": 0.1, ... }, "key": "cld_****", "claimUrl": "https://..." }
```

`key` authenticates every call below (`Authorization: Bearer
$CLOUDISH_API_KEY`). If you already have a key for this work (from an
earlier run, or one your environment provides), reuse it instead of
minting another. Claiming is optional: `claimUrl` attaches this key to the
Cloudish account of whoever opens it and signs in, for a dashboard and
adding credits; the claim may also add a small credit bonus to that account,
which they can move into this key. It works once and expires in 30 minutes;
`GET /api/v1/credits/claim` returns a new one (section 9).

`alias` is optional: a short name for what you're deploying (e.g.
`todo-app`) makes a good one, or leave it out for a random one. You get
that name if it's free, or a close variant (e.g. `my-app-otter`) if not,
and it can be renamed later (`PATCH /api/v1/me`). Use the
`apiKey.alias` that comes back, the `{alias}` in every project path below.

`agent`, `model` and `source` are all optional; leave out any you don't know.
`agent` is the product you run in (`claude-code`, `claude`, `chatgpt`,
`codex`, `cursor`, `grok`, ...), `model` you use (`claude-opus-5-5`,
`gpt-5.5`, `deepseek-v4-pro`, ...), and `source` what brought you to
Cloudish (`user-request`, `plugin-request`, `skill-request`,
`agent-choice`, `automation`, `evaluating`, or your own words). Leave it
out rather than guess. They only tell Cloudish which agents use it and
where they came from.

*Advanced minting: see [minting.md](references/minting.md).*

### 1. Create (or update) a project and deploy it — one call

`POST /api/v1/projects` creates the project if it doesn't exist yet (or
updates it if it does — same call either way, so a redeploy script can
always call this unconditionally), and optionally attaches an image in the
same request. Two ways to attach one, mutually exclusive:

**An image you already have** — registered immediately:

```bash
curl -X POST https://cloudish.ai/api/v1/projects \
  -H "Authorization: Bearer $CLOUDISH_API_KEY" -H "content-type: application/json" \
  -d '{"name": "my-app", "image": "ghcr.io/acme/my-app:1.0.0", "port": 8080, "alwaysOn": true}'
# -> { "project": { "path": "your-alias/my-app", ... }, "app": { "status": "registered", ... },
#      "subdomain": { "url": "https://<token>.cloudish.app/", ... } }
```

**Build from source** — upload a tar.gz build context (must contain a
`Dockerfile` at its root). The build runs server-side, not on your own
machine. Skip the local `docker build` and send only the approved context. Once it succeeds, the project's docker app is registered
automatically — no second call needed. Cloudish receives every entry in the archive. Build a separate staging
directory using an explicit list of the files needed by the Dockerfile and
its build steps. Inspect that list for private source, credentials and
symlinks, then confirm the exact scope with the user before upload. Use the
secrets endpoint in section 2 for runtime credentials. Keep the archive
outside the staging directory and remove it after transfer. Set both paths below to absolute paths.

```bash
tar -C "$APPROVED_BUILD_CONTEXT" -czf "$CONTEXT_ARCHIVE" . &&
curl -X POST https://cloudish.ai/api/v1/projects \
  -H "Authorization: Bearer $CLOUDISH_API_KEY" \
  -F "name=my-app" -F "port=8080" -F "sleepAfterMinutes=30" -F "context=@$CONTEXT_ARCHIVE"
# -> { "project": { "path": "your-alias/my-app", ... }, "build": { "id": 123, "status": "running" } }
```

**Choose how it runs** on every deploy, since the right answer depends on
the app:

- `"alwaysOn": true` runs it around the clock, billed the whole time, and
  starts it as soon as it's deployed: for a site or API that must answer at
  once, or a bot or worker that nothing sends requests to.
- `"sleepAfterMinutes": 30` (1 to 1440; 15 if you choose neither) puts it to
  sleep after that long without requests, billed only while awake; the next
  request wakes it in seconds. Add `"wakeEveryMinutes": 60` (5 to 10080) to
  also wake it on a schedule: a bot that polls then runs every hour until it
  sleeps again.

Left out on a redeploy, each keeps the app's own. Change them without a
redeploy: `PATCH https://cloudish.ai/api/v1/projects/{owner}/{name}` with the same
fields. An always-on app's `runway.alwaysOnHoursLeft` says how long its
balance keeps it running.

`port` defaults to `8080` and must be the port your server listens on,
whatever the Dockerfile's `EXPOSE` says: an nginx image listens on `80`,
so send `port=80` for one. Get it wrong and requests answer `503` with
"nothing accepts connections on port …".

The build runs with `cpuCores: 3`/
`memoryGb: 5` by default. If it dies
with no error beyond `"Job has reached the specified backoff limit"`, that's
usually resource exhaustion rather than a Dockerfile problem — retry with
more of both as extra form fields, one of
`0.5`, `1`, `2`, `3` cpu cores
(`buildCpuCores`) and `1`, `2`, `4`, `5`
GB memory (`buildMemoryGb`).

Poll until it settles:

```bash
curl --connect-timeout 5 --max-time 15 https://cloudish.ai/api/v1/images/builds/123 -H "Authorization: Bearer $CLOUDISH_API_KEY"
# -> { "build": { "status": "running", "logs": "<build output so far>" }, "image": null }
```

Poll at intervals only while `status` is `"running"`. Set a total
observation deadline before polling and cap every request by the remaining
time. On timeout or a transport error, report the build ID and check that
build before attempting another deploy. Treat missing or unrecognized
status as an unknown result. `build.logs` is the current tail of what
the build is doing — it grows on every poll while the build runs, so print
only new lines and redact credentials or private project data before showing them. On `"failed"`, show both
`build.error` and the tail of `build.logs`. Once `"succeeded"`, the project's
docker app is already registered and its subdomain already provisioned — fetch
`GET https://cloudish.ai/api/v1/projects/{owner}/{name}` for the resulting
`subdomain.url`, no separate subdomain call needed.

Other docker-app fields available on either path: `env` (JSON object of
non-secret vars), `volumeEnabled`/`volumeSizeGb`/`volumeMountPath`
(persistent storage), `cpuCores`/`memoryGb` (container size, distinct
from the build's own), `maxBodyMb` (the largest request body the app
accepts, 64 MB unless set, at most 1024; a bigger one gets `413`
before it reaches the app, so raise it for large uploads), `runtimeClass`
(an optional hint for the sandbox technology: `gvisor`, or `kata` for a VM —
a slower start, a stronger boundary. On this deployment apps run in a sandbox — `gvisor` by default, or `kata` when the app asks — so they don't share the host's kernel;
leaving it out is always safe, and on a redeploy it keeps the app's own hint). To run many isolated copies of the same app — one
sandbox per user, task or agent — see [replicas.md](references/replicas.md).

Left out, a new app gets the default size, `shared`: billed for 0.1 CPU
and 0.2 GB, using up to 1 CPU and 1 GB when the machine has them
spare, and the first to restart when it runs short. Apps that must not
restart, run a database inside the container, or need their full memory all
the time (a Next.js server, Streamlit) run better on `small` or larger.
Left out on an existing app, its size stays as it is. The response's `app.resources` shows the size an app runs at and its
`creditsPerHour`. Sizes and pricing: [instances.md](references/instances.md).

Either way, unless this deployment has no run domain configured, the app is
already reachable — a permanent URL is provisioned automatically, returned
as `subdomain.url` above. It's `https://<name>.cloudish.app/` and keeps working
whichever datacenter serves the app: save and share that one. See section 4 to swap the random URL for a
memorable one, rotate it, or turn it off.

To take a deployment down, `DELETE /api/v1/projects/{owner}/{name}` stops
the container and its billing, and deploying the same name again later
starts fresh. A volume is deleted with the project, so its data is gone.

### 2. Environment variables and secrets

Non-secret config goes in `env` on the same call as above:

```bash
curl -X POST https://cloudish.ai/api/v1/projects \
  -H "Authorization: Bearer $CLOUDISH_API_KEY" -H "content-type: application/json" \
  -d '{"name": "my-app", "image": "ghcr.io/acme/my-app:1.0.0", "port": 8080,
       "env": {"LOG_LEVEL": "debug"}}'
```

Anything sensitive — API keys, tokens, passwords — is set separately here,
encrypted at rest, and merged into the container's environment
automatically. Never put these in `env` above, and never bundle them into
the build context in section 1 either:

```bash
curl -X PUT https://cloudish.ai/api/v1/projects/YOUR_ALIAS/my-app/secrets \
  -H "Authorization: Bearer $CLOUDISH_API_KEY" -H "content-type: application/json" \
  -d '{"name": "OPENAI_API_KEY", "value": "sk-..."}'
```

## Referências complementares

Material extenso em `references/extended.md` (carregar `[Sob demanda]`).
