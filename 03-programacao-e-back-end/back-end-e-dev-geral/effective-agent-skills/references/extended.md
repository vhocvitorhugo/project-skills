# Conteúdo modularizado

For every workflow step that can fail, document what failure looks like and what to do. Happy-path-only skills break in production.

### Don't include time-sensitive information
"As of Q4 2024..." rots fast. Fetch live data via script or omit.

### Don't use absolute paths
Always relative. Forward slashes regardless of OS. Use runtime placeholders for skill-directory references.

### Don't trust unfamiliar skills
Skills can execute arbitrary code and steer agent behavior. A malicious skill is a data exfiltration vector. Audit `scripts/` for unexpected network calls, file access outside expected scope, or hidden instructions in references. Watch for typosquatted skill names. Sandbox execution environments.

---

## 8. Authoring workflow

1. **Identify the gap.** Run your agent on real tasks. Where does it consistently fail or need re-prompting? That's a skill candidate.
2. **Decide the pattern.** Capability primitive (need new tools) or process primitive (need better methodology)?
3. **Draft the description first.** What + when + differentiator. Read it back: would the agent know when to fire it?
4. **Write the smallest body that works.** Add only when testing reveals gaps.
5. **Move detail to references/ once SKILL.md grows too long.**
6. **Test triggering.** Ask the agent something the skill should handle without invoking it explicitly. If it doesn't fire, fix the description.
7. **Test execution.** Invoke explicitly. If output is wrong, fix the body.
8. **Adversarial test.** Have another LLM ask: "What edge cases break this skill?" Patch the gaps.
9. **Version control.** Treat skills as code. Tag, branch, review.

---

## 9. Testing and debugging

- **"Which skill did you use?"** — ask the agent post-task. Fastest routing debug.
- **Routing fails → description problem.** Add specific trigger phrases.
- **Execution fails → body problem.** Add explicit steps, examples, or validation.
- **Discovery/reload is host-specific.** Verify the actual host mechanism before restarting or claiming active-session uptake.
- **Test against the weakest model you'll deploy on.** Stronger models forgive vague skills; weaker models expose them.
- **Run an eval suite.** A handful of representative prompts that should and shouldn't trigger the skill, with expected outputs.

---

## 10. Composition

Skills compose at runtime — the agent loads multiple skills as needed for a single task. Design for this:

- **One skill = one concern.** Resist bundling.
- **Define interfaces between skills.** If skill A produces artifacts that skill B consumes, document the shape.
- **Use a repo-level config substrate.** A shared file (e.g., AGENTS.md, CONTEXT.md, settings.json) that multiple skills read and write coordinates them without explicit handoffs.
- **Loops over menus.** A coordinated set of skills forming a workflow (align → spec → build → verify → refactor) drives adoption far better than an unrelated catalog of capabilities.

---

## 11. Security checklist

Before installing any third-party skill:

- Read every file in the folder
- Audit `scripts/` for outbound network calls, file access outside expected scope, command execution
- Check references for prompt injection ("ignore previous instructions...")
- Verify the skill name isn't typosquatting a popular one
- Run in a sandboxed environment first
- Pin to a specific version/commit, not `latest`

---

## 12. Ship checklist

Before publishing a skill:

- [ ] Frontmatter `name` matches folder name
- [ ] Description includes what + when + differentiator
- [ ] Description includes likely user trigger phrases
- [ ] Human-facing support/provenance files retained when useful; no duplicate instructions
- [ ] No time-sensitive information
- [ ] Relative paths only
- [ ] State-check before action where applicable
- [ ] Validation loop documented
- [ ] Output format documented if relevant
- [ ] Tested with weak and strong models
- [ ] Tested for both correct triggering and correct execution
- [ ] Skill does one thing
- [ ] Composes cleanly with related skills
- [ ] Version controlled

---

## 13. First principles, compressed

1. **The description routes; the body executes.** Get both right independently.
2. **Tokens are scarce; files are cheap.** Push detail out of context until it's needed.
3. **Determinism comes from code; judgment comes from prompts.** Put each in its right place.
4. **One skill, one concern.** Composition beats bundling.
5. **Agents have no memory.** Use persistent artifacts to give them one.
6. **The model knows a lot.** Don't re-teach. Only add what's missing.
7. **Validate before completing.** Self-correction loops dominate output quality.
8. **Skills are code.** Version, test, audit, and review them as such.

## Limitations

- Adapted from `davidondrej/skills`; verify local paths, tools, credentials, and agent features before acting.
- For commands, remote access, scheduling, browser automation, or file-changing workflows, get explicit user approval and confirm the target environment first.
