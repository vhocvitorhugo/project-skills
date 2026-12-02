# Conteúdo modularizado

}
```
**Result format:** `Developers + AI agents`

### Processing Multi-Select Answers

When user selects multiple options, join them with " + ":

```python
# Example: User selects ["pytest", "WJTTC"]
selected = ["pytest", "WJTTC"]
value = " + ".join(selected)  # "pytest + WJTTC"
```

This creates readable, scannable values in the .faf file:
```yaml
stack:
  testing: pytest + WJTTC
  cicd: GitHub Actions + Cloud Build
```

## Example Session

```
User: /faf-go

Claude: Let me check your current .faf status.

[Runs: faf score --verbose]

Your score is 45%. Let's get you to Gold Code!

[Uses AskUserQuestion for project.goal]

User: [Selects option or types custom]

Claude: Great! Now let's capture why this project exists.

[Uses AskUserQuestion for human_context.why]

... continues until 100% ...

Claude: ✪ GOLD CODE ACHIEVED!
All active scoring slots are filled; accuracy and project coverage still need review.
```

## TodoWrite Integration

Track progress with todos:

```javascript
[
  {"content": "Answer project.goal question", "status": "completed"},
  {"content": "Answer human_context.why question", "status": "in_progress"},
  {"content": "Answer stack.database question", "status": "pending"},
  {"content": "Verify Gold Code achieved", "status": "pending"}
]
```

## CLI Fallback

Outside Claude Code, the same destination is reached with the CLI's own interactive interview:

```bash
faf go            # interactive terminal interview (--resume continues a session)
```

This skill is the **Claude-native** version of that interview — AskUserQuestion instead of terminal prompts. For structured, programmatic data, use `faf score --json`.

## Success Metrics

- User reaches 100% score
- All required fields filled with meaningful content
- No placeholder values (TBD, Unknown, None where inappropriate)
- User understands what each field is for

## On Completion

When 100% ✪ is achieved:

```
✪ 100% — Gold Code

project.faf: complete
CLAUDE.md:   synced from .faf
```

Optionally run `faf sync` to emit CLAUDE.md / AGENTS.md from the .faf. Your AI now starts every session with complete project context.

## Related Skills

- **faf-context** — the builder's quickstart: hand the AI what it needs to hit 100%, fast
- **faf-wizard** — done-for-you, one-click .faf for any project
- **faf-expert** — master the format: scoring internals, MCP config, bi-sync, the full 21-slot model

---

> .faf is the format. project.faf is the file.
> 100% ✪ AI-Readiness is the result.

---

*MIT · part of the FAF skill family (faf-context · faf-wizard · faf-expert). Native to Claude Code.*

## Limitations

- Use this skill only when the task clearly matches its upstream source and local project context.
- Verify commands, generated code, dependencies, credentials, and external service behavior before applying changes.
- Do not treat examples as a substitute for environment-specific tests, security review, or user approval for destructive or costly actions.
