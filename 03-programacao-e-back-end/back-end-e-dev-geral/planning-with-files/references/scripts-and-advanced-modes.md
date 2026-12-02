# Planning with Files — Scripts, Turn-Loop & Autonomous/Gated Modes

## Scripts

Helper scripts for automation:

- `scripts/init-session.sh` — Initialize planning files. With a name arg, creates an isolated plan under `.planning/YYYY-MM-DD-<slug>/` for parallel task workflows. Without args, writes `task_plan.md` at project root (legacy mode, backward-compatible).
- `scripts/set-active-plan.sh` — Switch or inspect the active plan pointer (`.planning/.active_plan`). Run with `--list` to show named plans and phase counts, with a plan ID to switch, or without args to show which plan is current.
- `scripts/resolve-plan-dir.sh` — Resolve the active plan directory. A set `$PLAN_ID` is a binding: it resolves or resolution stops, never another plan (issue #237). With no `$PLAN_ID`, multiple named plans refuse selection. A single named plan may use `.planning/.active_plan` or discovery by mtime; otherwise resolution falls back to the project root (legacy). Used internally by hooks.
- `scripts/check-complete.sh` — Verify all phases in the active plan are complete.
- `scripts/session-catchup.py`: Explicit same-project session-record aggregation or bounded replay (`--metadata` / `--replay`); bare invocation does not access host history.
- `scripts/attest-plan.sh` (and `.ps1`) — Lock the current `task_plan.md` content with a SHA-256 attestation (v2.37.0). Hooks then refuse to inject plan content if the file diverges from the attested hash. Use `--show` to print the stored hash, `--clear` to remove the attestation. See `/plan-attest` command.
- `scripts/plan-doctor.sh` — One-pass self-check for the mechanisms that fail silently (v3.6.0): plan resolution, hook injection, canonicalizer path shape, attestation state, install surfaces, per-fire hook latency. Run it whenever hooks seem quiet or after installing on a new machine. See `/plan-doctor` command.

### List saved plans

For agent-readable paths and state, add `--json` (PowerShell: `-Json`) to the listing command. This optional read-only mode includes root files, selection uncertainty and bounded paging. See [the inventory schema and worker handoff](plan-inventory.md). It never runs during ordinary activation.

To find a task before resuming it, run `sh "<skill-dir>/scripts/set-active-plan.sh" --list` or, in Windows PowerShell, `& "<skill-dir>/scripts/set-active-plan.ps1" -List`. Replace `<skill-dir>` with this installed skill directory and keep your current directory at the project root.

This read-only command lists named plans and phase progress under the current directory's `.planning/`. `[active]` marks the shared default pointer; it does not bind a session. Concurrent tasks still require each host's `PLAN_ID` or separate worktrees.

When hooks report that multiple plans are available, or every phase of a named plan is complete, run the listing command and tell the user which plans look finished. Archive only the plans the user approves: `--archive <id>` (PowerShell: `-Archive <id>`) previews the move to `.planning/.archive/`, `--yes` (`-Yes`) applies it, and `--restore <id>` (`-Restore <id>`) moves it back. Never archive on age or completion alone.

### Parallel task workflow

For independent tasks in the same repository, create a named plan for each and pin each agent host to its own plan:

```bash
# Terminal A: initialize, then use the exact PLAN_ID printed by the script.
./scripts/init-session.sh "Backend Refactor"
export PLAN_ID=2026-09-05-backend-refactor
# Start the agent from this terminal after setting PLAN_ID.

# Terminal B: use the different PLAN_ID printed for this task.
./scripts/init-session.sh "Incident Investigation"
export PLAN_ID=2026-09-05-incident-investigation
# Start the second agent from this terminal.
```

The IDs above are examples; initialization uses today's date and may add a numeric suffix. In PowerShell, set `$env:PLAN_ID` to the printed ID before starting the agent. Setting an environment variable inside an already-running agent's tool subprocess does not change the parent host's hook environment. Use separate worktrees when the host cannot be pinned per task.

`set-active-plan.sh` changes the repository's shared default pointer, so use it for sequential switching. It does not bind concurrent sessions. `PWF_PLAN_ROOT` chooses a project root; add `PLAN_ID` when that root contains several tasks. An `.attached` marker authorizes a session to receive context but does not select its plan. When session isolation is armed and multiple plans exist, the Codex, Hermes, Pi, and standalone hook routes refuse unpinned selection instead of following another session's pointer.

For several agents collaborating on one task, share its `PLAN_ID`, keep one orchestrator as the plan owner, and give workers separate ledgers or files.

### Shared parent directories (v3.9.0)

`PLAN_ID` is a slug resolved against the current directory, so it can only ever name a plan under `$(pwd)/.planning`. When an agent thread runs with its cwd at a shared parent (`/workspace`) while the real work lives in a nested project (`/workspace/project`), the parent's plan is the only one the hooks can see, and it used to be injected on every fire. `PWF_PLAN_ROOT` takes an absolute path and pins resolution to that root regardless of where the cwd sits. A pin that does not resolve stops injection rather than falling back.

When no pin is set, the plan was picked by the `.active_plan` pointer or by the newest plan directory, and a project directly below the root carries its own planning state, the hooks treat that as ambiguous and inject nothing:

```
[planning-with-files] Ambiguous plan: this cwd has an active plan and a nested
project below it has its own (project). Nothing injected. Pin the thread with
PWF_PLAN_ROOT=<absolute path> or PLAN_ID=<slug>.
```

An explicit `PLAN_ID` or `PWF_PLAN_ROOT` can skip that nested-root check. An attachment marker alone cannot. When isolation is armed, several tasks within one root still require `PLAN_ID`. Detection looks one directory deep, so a project nested further down is not detected.
- `scripts/session-catchup.py`: With explicit `--metadata` or `--replay`, reads same-project records from the active host store. OpenCode uses the read-only SQLite store at `${XDG_DATA_HOME:-~/.local/share}/opencode/opencode.db`.


## Claude Code Turn-Loop Integration (v2.38.0+)

Claude Code shipped three new turn-loop primitives in May 2026: `/loop` (v2.1.72), `/goal` (v2.1.139), and the `PreCompact` hook event. v2.38.0 wires the planning workflow into all three.

### Install scope: plugin vs skill-only (v2.42.0 clarification)

Not every install path ships every surface in this section. Two distinct install routes exist:

| Install route | What you get | `/plan-goal`, `/plan-loop` available? |
|---|---|---|
| `/plugin marketplace add OthmanAdi/planning-with-files` then `/plugin install` | SKILL.md, scripts, templates, **plus `commands/` folder** | Yes, as `/plan-goal` and `/plan-loop` |
| `npx skills add OthmanAdi/planning-with-files` (or ClawHub) | SKILL.md, scripts, templates only | No, follow the manual fallback below |

Plugin installs register six lifecycle events from `hooks/hooks.json`, including quiet `SessionStart` recovery. Standalone skill installs register the five hooks in this SKILL.md frontmatter only after the skill is invoked for that session, so they have no startup recovery. The `/plan-goal` and `/plan-loop` slash commands live in `commands/` at the repository root and are available from the versioned plugin cache. Skill-only installs land at `~/.claude/skills/planning-with-files/` and do not include `commands/`.

The standalone `scripts/skill-hook.sh` reads the host's JSON session identity. UserPromptSubmit emits plain context; PreToolUse and PostToolUse emit the event's `additionalContext` JSON. The progress reminder fires at most once per turn when a usable session identity and private cache are available, and repeats when those are unavailable. All five events follow the same plan selection and opt-out checks.

Both slash commands carry `disable-model-invocation: true`, so invoke them explicitly. If a command is unavailable on a skill-only install, the manual fallback below produces the same planning-file result.

### PreCompact hook (auto)

Both supported routes register a `PreCompact` hook with matcher `"*"`. It fires for manual and automatic compaction after the relevant hook route is active. With a selected plan, it prints a progress reminder and the recorded `Plan-SHA256` when present. It stays silent without a plan and never blocks compaction.

The current [Claude Code hook reference](https://code.claude.com/docs/en/hooks#precompact-output) describes successful PreCompact stdout as instructions for the compaction summary. This hook does not write planning files or start a separate tool-writing turn, so its reminder does not guarantee that unsaved progress reaches disk. Keep progress current during the task and recover from the selected files after compaction. The recorded digest can be compared with the plan bytes; it does not establish human approval.

### `/plan-goal` slash command

Composes with Claude Code's `/goal`. Derives a goal condition from the active plan and forwards it to `/goal`, so the agent keeps working until the plan file actually reports complete.

```
/plan-goal                                # default: "all phases report Status: complete"
/plan-goal until all tests pass           # appends user clause to default
```

`/plan-goal` does not replace `/goal`. `/goal "anything"` still works.

### `/plan-loop` slash command

Composes with Claude Code's `/loop`. Default 10-minute tick re-reads the planning files, runs `check-complete`, and writes a `progress.md` entry if nothing changed since the last tick.

```
/plan-loop                                # default 10m cadence, default tick prompt
/plan-loop 5m                             # override interval
/plan-loop 15m custom prompt              # override interval + prompt
```

For a "babysit until done" workflow, combine `/plan-loop` (cadence) with `/plan-goal` (termination criterion).

### Manual fallback when `/plan-goal` / `/plan-loop` are unavailable (v2.42.0)

For skill-only installs (no `commands/` folder) or sessions where the slash command refuses to fire, the model can produce the same effect by executing the wrapper steps inline.

For parallel tasks, pin each host with its task's `PLAN_ID` before starting it, or use separate worktrees. Set `PWF_PLAN_ROOT` when the project root differs from the host's working directory. `.planning/.active_plan` is a shared default; switching it does not bind parallel sessions to their tasks.

**Manual `/plan-goal` procedure:**

1. If set, validate `PWF_PLAN_ROOT` as an absolute, existing project root. When `PLAN_ID` is set, use the installed `scripts/resolve-plan-dir.sh` (or `.ps1`) and stop if it returns no directory; the explicit pin was rejected. With `PLAN_ID` unset, first run the resolver with `--check-ambiguity` (`-CheckAmbiguity` in PowerShell); if it returns `PWF_PLAN_AMBIGUOUS_V1`, stop and set a task-specific `PLAN_ID`. Then run the resolver normally and read the selected directory. If it returns no directory and the project root has `task_plan.md`, use the legacy root files; otherwise stop recovery.
2. Read the resolved `task_plan.md`.
3. Compose a goal condition. Default: `"all phases in task_plan.md report Status: complete and check-complete.sh reports ALL PHASES COMPLETE"`. If the user passed additional clauses, append them.
4. Issue Claude Code's native `/goal <condition>` (CC primitive, always available).
5. Confirm to the user: print the condition + active plan ID + remind that `/goal clear` cancels.
6. Refuse if `task_plan.md` does not exist; direct the user to run init first.

**Manual `/plan-loop` procedure:**

1. Parse args: first arg matching `^\d+[smhd]$` is the interval (default `10m`), remaining args are an optional task prompt.
2. Resolve the active plan as above.
3. Compose the loop tick prompt. If user passed a task prompt, use it verbatim. Otherwise use the planning-aware default that re-reads `task_plan.md` and `progress.md`, runs `scripts/check-complete.sh`, and writes a `progress.md` entry if no progress was logged since the last tick.
4. Issue Claude Code's native `/loop <interval> <prompt>` (CC primitive, always available).
5. Confirm to the user: print interval + active plan ID + remind that bare `/loop` runs the built-in maintenance prompt.

Both procedures match what the `commands/plan-goal.md` and `commands/plan-loop.md` files would have fed the model when invoked. The native `/loop` and `/goal` primitives are always available in Claude Code; only the planning-aware wrapper is plugin-scoped.

### `loop.md` template

Claude Code's bare `/loop` reads `.claude/loop.md` (project) or `~/.claude/loop.md` (user). v2.38 ships a planning-aware template at `templates/loop.md`. Install once:

```bash
# Resolve the host-provided installation folder, or set it explicitly.
PWF_SKILL_DIR="${CLAUDE_SKILL_DIR:-${CLAUDE_PLUGIN_ROOT:-$HOME/.claude/skills/planning-with-files}}"
# user-wide
cp "${PWF_SKILL_DIR}/templates/loop.md" ~/.claude/loop.md

# project-specific
cp "${PWF_SKILL_DIR}/templates/loop.md" .claude/loop.md
```

After install, bare `/loop <interval>` runs the planning-aware tick.


## Autonomous and Gated Modes (v3)

v3 adds two opt-in modes for long-running agentic work with strong models (Opus 4.8, Fable 5, GPT 5.5 class). Both key off an explicit marker file in the plan directory. Without a mode marker, the legacy content format remains active. Since v3.24.0, Claude Code suppresses repeated unchanged PreToolUse views when session identity and private cache storage are available.

The mode is set by writing a `.mode` file next to the plan (`.planning/<id>/.mode`, or `./.mode` in legacy root mode). `init-session` writes it for you when you pass `--autonomous` or `--gated`.

### The legacy invariant (promise)

With no `.mode` file and no other v3 marker, plan injection preserves the v2.43 content format, including the raw `progress.md` tail and the `===BEGIN PLAN DATA===` / `===END PLAN DATA===` delimiters. Autonomous and gated behavior remains opt-in. Since v3.18.3, completed plans are silent through the shared Stop gate and Codex Stop hook. Explicit `check-complete.sh` or `check-complete.ps1` calls without the gate flag still report completion; incomplete-plan notices and gate decisions are unchanged.

### Unchanged-view suppression (v3.24.0)

Claude Code's plugin and standalone skill hooks remember the last successfully emitted PreToolUse view for each session and agent. UserPromptSubmit seeds that view from the same validated plan snapshot, so unchanged tool calls add no repeated plan context. A change inside the selected head or smart view, a plan switch, or a rendering-mode change refreshes it once. Edits outside a plain 30-line head do not change that view; the full plan remains on disk.

Recovery and compaction events reset this state. Missing session identity, an unavailable interpreter, or an unsafe or unavailable private cache keeps repeated injection. Set `PWF_PRETOOL=always` in the host environment before starting Claude Code to request a view on every matched tool call. Path selection and attestation checks still run before suppression; this option does not bypass them. Autonomous and gated modes keep their existing PreToolUse behavior.

### What each mode does

| | Legacy (default) | Autonomous | Gated |
|---|---|---|---|
| Turn-start injection (UserPromptSubmit) | Full plan head + raw progress tail | Full plan head + structured ledger summary | Full plan head + structured ledger summary |
| Per-tool-call injection (PreToolUse) | Claude Code: refreshes each changed view; repeats without a usable cache | Dropped (recitation policy) | Dropped (recitation policy) |
| Stop event | Advisory only, never blocks | Advisory only, never blocks | Completion gate may block (host-aware) |
| Attestation | Opt-in | Default-on at init | Default-on at init |
| Progress injection | Raw `tail -20 progress.md` | `ledger-summary.sh` synthesized block | `ledger-summary.sh` synthesized block |

Autonomous mode omits PreToolUse plan context, including changes to the view during a turn. Turn-start injection remains in every mode so the agent can recover the selected plan from disk.

Gated mode adds the completion gate on top of autonomous behavior. The gate is the termination oracle: it judges the plan artifact on disk, not the conversation transcript, which is why it beats a transcript-bound evaluator that can be hallucinated.

### Structure-aware injection (v3.8.0, opt-in)

The default injection is `head -50` (turn start) and `head -30` (per tool call), which is position-blind: late in a long plan the in_progress phase, the Decisions journal, and the Errors table all sit past the injected window, so every injection pays the token cost while the window no longer carries the active phase. Opt in with `PWF_INJECT=smart` in the environment, or an `inject-smart` token in the plan's `.mode` file, and the injection instead emits: the plan title, the Goal / Next Step / Current Phase sections, a phase count, the full first in_progress phase section, and the last 3 rows of Decisions Made. Plans without `### Phase` headings fall back to the plain head. `inject-smart` alone does not activate any other v3 behavior; it composes with autonomous and gated modes (`init-session` mode tokens are space-separated in `.mode`). With neither the env var nor the token present, output is byte-identical to the legacy shape.

### Parallel-write guard (v3.10.0, on by default)

Two sessions sharing one plan directory can both write `task_plan.md` from the same read. The later write silently discards the earlier one's work, and nothing notices: injection, `plan-doctor` and the Stop gate all read the clobbered file as an ordinary edit. Attestation does not cover this. It compares against a baseline a human approved once, it reports a collaborator's edit with the same `[PLAN TAMPERED]` wording as a hostile rewrite, and it is a read-side gate that cannot stop the stale write from landing.

The guard compares progress between turn-start fires rather than hashes. Checked items and completed phases only go up during normal work, so a DECREASE means work that was on disk is gone. Forward motion stays silent, which is what keeps the signal worth reading, and both markers are language-neutral because every translated template keeps the literal English `**Status:** complete` token. On a decrease it prints one advisory line naming how much was lost and pointing at `git diff`, then injects normally. It never blocks: this hook always exits 0 and this guard does not intercept writes. Archiving completed phases also trips it. Turn it off with `PWF_PLAN_GUARD=0` or a `plan-guard-off` token in `.mode`.

This is an advisory check after a write, not a lock or merge mechanism. It does not detect overwritten `progress.md` or `findings.md`, or plan changes that preserve the completion counts. Keep a single writer for shared summaries and separate files for workers.

Known ceiling: the marker is keyed on the plan path, not the session, so the warning reaches whichever session fires next rather than specifically the one holding the stale copy. Per-session keying needs `PWF_SESSION_ID`, which most hosts never set.

### Gate decision table

The Stop gate blocks ONLY when all of these hold. Any single failure allows the stop. This is the lesson from issue #178: an incomplete plan is a normal state, not an error, and accidental blocking infuriates users.

1. Mode is gated (the `.mode` file contains `gate`).
2. An `in_progress` phase exists (not merely COMPLETE < TOTAL).
3. `stop_hook_active` is false on the Stop hook stdin (already inside a forced continuation means allow stop).
4. Block count is below the cap (default 20, `PWF_GATE_CAP` to override, reset at init-session). The cap counts blocks within the current phase: a phase that completed since the previous block starts a fresh budget.
5. The progress fingerprint changed since the previous block. It combines completed and in-progress phase counts, `progress.md` lines, and total worker-ledger lines; an unchanged fingerprint allows the stop.

The block reason is a fixed template plus the phase NAME only. Plan body text never enters the reason. Outside gated mode the wording is always advisory, never imperative (PR #180 lesson: imperative text in a `reason` field becomes a continuation command).

### Host capability tiers

The gate mechanism is host-aware. Not every host can hard-block a stop.

| Tier | Hosts | Gate mechanism |
|---|---|---|
| 1: hard block | Claude Code, Codex CLI, OpenAI Codex API, Continue.dev | `{"decision":"block"}` / exit 2 |
| 2: follow-up inject | Cursor, Pi, Kiro, Hermes Agent, OpenCode (native plugin) | agent_end follow-up message + own counter; Hermes answers `pre_verify` with a bounded continuation |
| 3: notify only | Gemini CLI, rest (OpenCode without the plugin) | systemMessage only, no enforcement |

Hosts without a blocking Stop hook still get autonomous mode (low recitation + ledger). They do not get gate enforcement; the gate degrades to a notification. This is documented honestly: the gate is real enforcement only on Tier 1.

### Runaway guards

The gate carries its own guards so a runaway loop cannot run unbounded, independent of any undocumented host behavior:

- Persistent block counter in `.planning/<id>/.stop_blocks`, reset at init-session and restarted by a completed phase. Without the reset, a previous run's count would let the next run stop instantly; without the per-phase restart, the cap becomes a lifetime total that ends a long plan (issue #376).
- Cap (default 20) on consecutive blocks within a phase. At the cap, the gate allows the stop.
- Stall detection: the fingerprint combines completed and in-progress phase counts, `progress.md` lines, and total worker-ledger lines. An unchanged fingerprint means the model is not progressing, so the gate allows the stop.
- `stop_hook_active` and the host block cap are backstops, not the primary guard. The counter and stall detector are deterministic and do not depend on undocumented platform fields.

### Ledger contract summary

In autonomous and gated mode the raw `progress.md` tail injection is replaced by a synthesized summary from `scripts/ledger-summary.sh`. The summary reports tick count, phase complete/total, the in_progress phase heading, and the last event type per agent. No free text from disk reaches the model context, and the block carries no timestamps, so it is KV-cache stable by construction.

The machine ledger lives at `.planning/<id>/ledger-<agent>.jsonl`, append-only, one JSON object per line. Workers append to their own ledger; the orchestrator owns `task_plan.md`. The gate's stall detector compares phase counts, `progress.md` lines, and total worker-ledger lines rather than file mtimes. See `scripts/ledger-append.sh` and `scripts/ledger-summary.sh`.

### Trying it

```bash
# autonomous: low recitation + default-on attestation + ledger summary
sh scripts/init-session.sh --autonomous "Long Research Run"

# gated: autonomous behavior plus the completion gate
sh scripts/init-session.sh --gated "Build Pipeline"
```


## Advanced Topics

- **Manus Principles:** See [reference.md](reference.md)
- **Real Examples:** See [examples.md](examples.md)
