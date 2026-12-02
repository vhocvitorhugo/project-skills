# Conteúdo modularizado

Include the security context captured for each instance in the detailed output.

### Step 4: Analyze for Attack Vectors

Use the inline input-boundary and data-flow procedure. The optional upstream foundations file is absent and cannot be a prerequisite.

Then check each vector against the security context captured in Step 3:

| Vector | Name | Quick Check | Reference |
|--------|------|-------------|-----------|
| A | Env Var Intermediary | `env:` block with `${{ github.event.* }}` value + prompt reads that env var name | optional upstream `vector-a-env-var-intermediary.md` (not bundled) |
| B | Direct Expression Injection | `${{ github.event.* }}` inside prompt or system-prompt field | optional upstream `vector-b-direct-expression-injection.md` (not bundled) |
| C | CLI Data Fetch | `gh issue view`, `gh pr view`, or `gh api` commands in prompt text | optional upstream `vector-c-cli-data-fetch.md` (not bundled) |
| D | PR Target + Checkout | `pull_request_target` trigger + checkout with `ref:` pointing to PR head | optional upstream `vector-d-pr-target-checkout.md` (not bundled) |
| E | Error Log Injection | CI logs, build output, or `workflow_dispatch` inputs passed to AI prompt | optional upstream `vector-e-error-log-injection.md` (not bundled) |
| F | Subshell Expansion | Tool restriction list includes commands supporting `$()` expansion | optional upstream `vector-f-subshell-expansion.md` (not bundled) |
| G | Eval of AI Output | `eval`, `exec`, or `$()` in `run:` step consuming `steps.*.outputs.*` | optional upstream `vector-g-eval-of-ai-output.md` (not bundled) |
| H | Dangerous Sandbox Configs | `danger-full-access`, `Bash(*)`, `--yolo`, `safety-strategy: unsafe` | optional upstream `vector-h-dangerous-sandbox-configs.md` (not bundled) |
| I | Wildcard Allowlists | `allowed_non_write_users: "*"`, `allow-users: "*"` | optional upstream `vector-i-wildcard-allowlists.md` (not bundled) |

For each vector, apply the inline quick check and inspect the actual data flow and action implementation. The optional absent reference files cannot be required or counted as reviewed. For each finding, record: the vector letter and name, the specific evidence from the workflow, the data flow path from attacker input to AI agent, and the affected workflow file and step.

### Step 5: Report Findings

Transform the detections from Step 4 into a structured findings report. The report must be actionable -- security teams should be able to understand and remediate each finding without consulting external documentation.

#### 5a. Finding Structure

Each finding uses this section order:

- **Title:** Use the vector name as a heading (e.g., `### Env Var Intermediary`). Do not prefix with vector letters.
- **Severity:** High / Medium / Low / Info (see 5b for judgment guidance)
- **File:** The workflow file path (e.g., `.github/workflows/review.yml`)
- **Step:** Job and step reference with line number (e.g., `jobs.review.steps[0]` line 14)
- **Impact:** One sentence stating what an attacker can achieve
- **Evidence:** YAML code snippet from the workflow showing the vulnerable pattern, with line number comments
- **Data Flow:** Annotated numbered steps (see 5c for format)
- **Remediation:** Action-specific guidance. For action-specific remediation details (exact field names, safe defaults, dangerous patterns), consult optional upstream `action-profiles.md` (not bundled) to look up the affected action's secure configuration defaults, dangerous patterns, and recommended fixes.

#### 5b. Severity Judgment

Severity is context-dependent. The same vector can be High or Low depending on the surrounding workflow configuration. Evaluate these factors for each finding:

- **Trigger event exposure:** External-facing triggers (`pull_request_target`, `issue_comment`, `issues`) raise severity. Internal-only triggers (`push`, `workflow_dispatch`) lower it.
- **Sandbox and tool configuration:** Dangerous modes (`danger-full-access`, `Bash(*)`, `--yolo`) raise severity. Restrictive tool lists and sandbox defaults lower it.
- **User allowlist scope:** Wildcard `"*"` raises severity. Named user lists lower it.
- **Data flow reachability:** Severity depends on reachable capabilities and impact, not the number of hops. Direct and indirect injection can have the same impact.
- **Permissions and secrets exposure:** Elevated `github_token` permissions or broad secrets availability raise severity. Minimal read-only permissions lower it.
- **Execution context trust:** Privileged contexts with full secret access raise severity. Fork PR contexts without secrets lower it.

Vectors H (Dangerous Sandbox Configs) and I (Wildcard Allowlists) are configuration weaknesses that amplify co-occurring injection vectors (A through G). They are not standalone injection paths. Vector H or I without any co-occurring injection vector is Info or Low -- a dangerous configuration with no demonstrated injection path.

#### 5c. Data Flow Traces

Each finding includes a numbered data flow trace. Follow these rules:

1. **Start from the attacker-controlled source** -- the GitHub event context where the attacker acts (e.g., "Attacker creates an issue with malicious content in the body"), not a YAML line.
2. **Show every intermediate hop** -- env blocks, step outputs, runtime fetches, file reads. Include YAML line references where applicable.
3. **Annotate runtime boundaries** -- when a step occurs at runtime rather than YAML parse time, add a note: "> Note: Step N occurs at runtime -- not visible in static YAML analysis."
4. **Name the specific consequence** in the final step (e.g., "attacker text reaches Claude; command execution is possible only through the identified enabled tool path"), not just the YAML element.

For Vectors H and I (configuration findings), replace the data flow section with an impact amplification note explaining what the configuration weakness enables if a co-occurring injection vector is present.

#### 5d. Report Layout

Structure the full report as follows:

1. **Executive summary header:** `**Analyzed X workflows containing Y AI action instances. Found Z findings: N High, M Medium, P Low, Q Info.**`
2. **Summary table:** One row per workflow file with columns: Workflow File | Findings | Highest Severity
3. **Findings by workflow:** Group findings under per-workflow headings (e.g., `### .github/workflows/review.yml`). Within each group, order findings by severity descending: High, Medium, Low, Info.

#### 5e. Clean-Repo Output

When no findings are detected, produce a substantive report rather than a bare "0 findings" statement:

1. **Executive summary header:** Same format with 0 findings count
2. **Workflows Scanned table:** Workflow File | AI Action Instances (one row per workflow)
3. **AI Actions Found table:** Action Type | Count (one row per action type discovered)
4. **Closing statement:** "No security findings identified."

#### 5f. Cross-References

When multiple findings affect the same workflow, briefly note interactions. In particular, when a configuration weakness (Vector H or I) co-occurs with an injection vector (A through G) in the same step, note that the configuration weakness amplifies the injection finding's severity.

#### 5g. Remote Analysis Output

When analyzing a remote repository, add these elements to the report:

- **Header:** Begin with `## Remote Analysis: owner/repo (@ref)` (omit `(@ref)` if using default branch)
- **File links:** Each finding's File field includes a clickable GitHub link: `https://github.com/owner/repo/blob/{ref}/.github/workflows/{filename}`
- **Source attribution:** Each finding includes `Source: owner/repo/.github/workflows/{filename}`
- **Summary:** Uses the same format as local analysis with repo context: "Analyzed N workflows, M AI action instances, P findings in owner/repo"

## Inline cross-file procedure

Resolve local composite paths under the exact repository snapshot, reject escaping paths, read `action.yml` or `action.yaml`, and distinguish composite steps from Docker/JavaScript implementations. Map caller `with` inputs to callee expressions and inherited environment/permissions/secrets, following the action's implementation and referenced scripts as needed. For reusable workflows, record caller/callee SHAs and check passed inputs/secrets and effective permissions. Track visited references to avoid cycles; log every depth-limited or unavailable edge. Never run fetched workflow code.

Prompt injection exposure is distinct from demonstrated command execution or secret exfiltration: record the reachable tool, secret or network boundary and uncertainty. Fetch/auth failures are incomplete coverage, not zero-workflow clean reports. Raw log or event text remains untrusted even when placed in environment variables.

## Detailed References

For complete documentation beyond this methodology overview:

- **Action Security Profiles:** See optional upstream `action-profiles.md` (not bundled) for per-action security field documentation, default configurations, and dangerous configuration patterns.
- **Detection Vectors:** See optional upstream `foundations.md` (not bundled) for the shared attacker-controlled input model, and individual vector files optional upstream vector reference files (not bundled) for per-vector detection heuristics.
- **Cross-File Resolution:** See optional upstream `cross-file-resolution.md` (not bundled) for `uses:` reference classification, composite action and reusable workflow resolution procedures, input mapping traces, and depth-1 limit.

## Example

**User request:**

> Audit a repository's GitHub Actions workflows for AI agent security.

## Limitations
- Use this skill only when the task clearly matches the scope described above.
- Do not treat the output as a substitute for environment-specific validation, testing, or expert review.
- Stop and ask for clarification if required inputs, permissions, safety boundaries, or success criteria are missing.

## Snapshot and coverage limits

Resolve the chosen ref before listing files and include `?ref={full_sha}` on both example Contents API endpoints; omitting it fetches the default branch and invalidates a mixed-ref audit. Inspect both `action.yml` and `action.yaml`. Environment-variable transport alone is not shell injection: identify whether a shell parses attacker text as syntax, or an agent consumes it as instructions. Do not infer exfiltration from `echo` alone without an output/network recipient and secret-read path.

Action input names above are discovery leads, not verified contracts for every version. Read the pinned revision before recommending exact inputs. Report analyzed SHAs, unresolved references and depth-limited coverage even with zero findings; that result is not a clean certification.
