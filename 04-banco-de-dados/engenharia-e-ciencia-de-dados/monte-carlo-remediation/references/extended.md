# Conteúdo modularizado


Don't assume any particular tool is available. But also don't assume MCP is the only option — a `gh pr create` via the CLI works just as well as a GitHub MCP tool.

For detailed guidance on discovery across all three categories, read `references/tool-discovery.md`.

#### Capability assessment

After checking, summarize what's available:

**Example:**
> "For this remediation, I can:
> - ✅ Investigate via Monte Carlo (MCP connected)
> - ✅ Restart the Airflow DAG (Airflow MCP connected)
> - ✅ Create a code fix (`gh` CLI available)
> - ❌ Rerun the dbt job (no dbt Cloud MCP or `dbt` CLI found)"

#### Graceful degradation

When no tool (MCP, CLI, or API) is available for a needed action:

1. **Always produce the remediation plan** — describe exactly what needs to happen, step by step
2. **Provide runnable commands** — give the user the exact commands they can run manually (e.g., `airflow dags trigger <dag_id>`, `dbt run --select <model>`)
3. **Present findings and ask for next steps** — tell the user what you found, what you recommend, and ask how they'd like to proceed
4. **Document on the alert** — use `create_or_update_alert_comment` to record the diagnosis and recommended fix

---

### Workflow 3: Remediation execution

**Goal:** Take the appropriate action to fix the root cause, with safety rails.

Read `references/patterns.md` for detailed examples of common remediation patterns.

#### Step 1: Select remediation action

Based on the TSA root cause and available tools, determine the action:

| Root Cause Signal (from TSA) | Typical Remediation | Required Capability |
| ---------------------------- | ------------------- | ------------------- |
| Pipeline/DAG failure or delay | Restart the failed pipeline or task | Pipeline orchestration |
| dbt model failure | Rerun the failed dbt job | dbt operations |
| Schema change (upstream) | Assess impact, update downstream models or revert | Code changes |
| Volume anomaly (missing data) | Check upstream pipeline, trigger backfill | Pipeline orchestration + warehouse |
| Volume anomaly (duplicate data) | Identify and remove duplicates, fix pipeline | Warehouse + code changes |
| Permission/access error | Present findings, recommend user escalates to data platform team | None (user decides) |
| Infrastructure issue | Present findings, recommend user escalates to platform/ops team | None (user decides) |
| Unknown or complex root cause | Present full context and ask user for next steps | None (user decides) |

**If the root cause maps to multiple possible actions**, present the options to the user with tradeoffs and let them choose.

**If the root cause doesn't clearly map to any pattern**, read `references/patterns.md` for the "Unknown / complex" pattern, which focuses on presenting full context to the user and asking for direction.

#### Step 2: Present the remediation plan

**BEFORE executing anything**, present the plan to the user:

> "Based on the investigation:
>
> **Root cause:** [TSA summary]
> **Proposed action:** [what you want to do]
> **Reasoning:** [why this action addresses the root cause]
> **Risk:** [what could go wrong, blast radius]
> **Rollback:** [how to undo if the fix causes new problems]"

#### Step 3: Execute (with safety rails)

Before executing, read `references/safety.md` for the full safety protocol. The essentials:

- **Explain before executing** — never take action without telling the user what and why
- **Confirm destructive operations** — wait for explicit user approval
- **Ask the user when uncertain** — don't guess at a fix
- **One action at a time** — execute one action, then decide next step
- **Log necessary redacted evidence** — document authorized actions on the alert via `create_or_update_alert_comment`

---

### Workflow 4: Post-remediation

Alert comments, ownership and status are external writes. Use only authorization already given for that exact incident/action; draft the update if absent. Never send Slack/email/page notifications without explicit user instruction.

**Goal:** Close out the incident properly — update status, document, and prevent recurrence.

#### Step 1: Update the alert

Ask the user what status to set:

- `FIXED` — the root cause was identified and remediated
- `EXPECTED` — the alert fired on expected behavior (e.g., planned maintenance)
- `NO_ACTION_NEEDED` — the issue resolved itself or is not actionable

Then call `update_alert(alert_id="<alert_uuid>", status="<chosen_status>")`.

#### Step 2: Document the remediation

```
create_or_update_alert_comment(
  alert_id="<alert_uuid>",
  comment="## Remediation Summary\n\n**Root cause:** [TSA findings]\n**Action taken:** [what was done]\n**Result:** [outcome]\n**Remediated by:** AI agent via remediation skill\n**Timestamp:** [ISO timestamp]"
)
```

#### Step 3: Consider prevention

After remediating, briefly assess whether this issue is likely to recur:

- **If the root cause is systemic** (e.g., a flaky pipeline, a missing monitor): suggest adding a monitor or creating a ticket to address the underlying issue
- **If it was a one-off** (e.g., infrastructure blip, manual error): document and move on

Do not automatically create monitors or tickets — suggest them and let the user decide.

---

## Common mistakes to avoid

- **NEVER execute a remediation action without presenting the plan first.** The user must understand what you're about to do.
- **NEVER skip the investigation phase.** A wrong diagnosis leads to a wrong fix — or worse, a fix that causes new problems.
- **NEVER assume external MCP tools are available.** Always check first. A missing tool is not an error — present findings to the user and ask for next steps.
- **NEVER chain multiple remediation actions without verifying each one.** One action at a time.
- **NEVER modify data directly** (DELETE, UPDATE, DROP) without explicit user confirmation AND a clearly stated rollback plan.
- **NEVER mark an alert as FIXED before verifying the fix.** Check that the underlying condition has actually improved.
- **NEVER remediate silently.** Always document what was done via `create_or_update_alert_comment`.

## Limitations

- Use this skill only when the task clearly matches its upstream source and local project context.
- Verify commands, generated code, dependencies, credentials, and external service behavior before applying changes.
- Do not treat examples as a substitute for environment-specific tests, security review, or user approval for destructive or costly actions.
