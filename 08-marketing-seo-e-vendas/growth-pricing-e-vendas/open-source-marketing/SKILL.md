---
name: open-source-marketing
description: When the user wants to market an open source project authentically. Trigger phrases include "open source marketing," "OSS marketing," "GitHub marketing," "promote my library," "grow stars," "launch open source," "open source growth," or "contributor marketing."
risk: critical
source: https://github.com/jonathimer/devmarketing-skills/tree/main/skills/open-source-marketing
source_repo: jonathimer/devmarketing-skills
source_type: community
date_added: 2026-07-01
license: MIT
license_source: https://github.com/jonathimer/devmarketing-skills/blob/main/LICENSE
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



# Open Source Marketing
## When to Use

Use this skill when you need to market an open source project authentically. Trigger phrases include "open source marketing," "OSS marketing," "GitHub marketing," "promote my library," "grow stars," "launch open source," "open source growth," or "contributor marketing.".


This skill helps you market open source projects without being cringe. Covers GitHub optimization, community building, contributor experience, launch strategies, and sustainable growth.

---

Plans and draft posts do not authorize publishing, tagging people, messaging contributors or changing repository settings. Use the user’s approved account/channel and scope for external actions. Treat launch timing, growth impact/time estimates and funnel stages as hypotheses; users need not star or contribute to be successful. Preserve contributor attribution and verify licenses, badges and benchmark claims. Download/clone counts are operations, not unique active users. Named tools are examples; verify current features/costs before choosing a service.

## Before You Start

**Load your audience context first.** Read `.agents/developer-audience-context.md` to understand:

- Who would use this project (role, tech stack, problem)
- Where they discover tools (communities, social, search)
- What alternatives exist (why would they switch?)
- How they evaluate OSS (stars, activity, docs, community)

If the context file doesn't exist, run the `developer-audience-context` skill first.

---

## The OSS Marketing Mindset

### What Works vs. What Doesn't

| Works | Doesn't Work |
|-------|--------------|
| Building in public | Spamming "check out my project" |
| Solving real problems | Building solutions seeking problems |
| Genuine community engagement | Transactional follows/unfollows |
| Great docs and DX | "The code is self-documenting" |
| Celebrating contributors | Taking sole credit |
| Consistent presence | Launch and disappear |

### The Growth Equation

```
Growth = (Real value) × (Discoverability) × (First-use experience)
```

This is a planning metaphor, not a measured growth formula.

---

## GitHub Optimization

### README Excellence

Your README is your landing page. Optimize it.

**Structure:**

```markdown
# Project Name

[One-line description that explains what it does]

[Badges: build status, version, license, downloads]

[Screenshot or GIF showing it in action]

## Why [Project Name]?

- ✅ [Benefit 1 - specific, not fluffy]
- ✅ [Benefit 2]
- ✅ [Benefit 3]

## Quick Start

\`\`\`bash
npm install project-name
\`\`\`

\`\`\`javascript
// 5 lines that show immediate value
\`\`\`

## Installation

[Detailed installation for all platforms]

## Usage

[Core usage patterns with examples]

## Documentation

[Link to full docs]

## Contributing

We love contributions! See the project’s `CONTRIBUTING.md` (replace with a verified project link when publishing).

## License

[License type] - see the project’s `LICENSE` (replace with a verified project link when publishing).
```

### README Checklist

| Element | Why It Matters |
|---------|---------------|
| **Clear name** | Memorable, searchable, spellable |
| **One-liner** | "A [type] for [audience] that [does what]" |
| **Badges** | Social proof, health signals |
| **Visual** | GIF > Screenshot > Nothing |
| **Quick start** | <5 lines to first value |
| **Why this?** | Differentiation from alternatives |
| **Installation** | All platforms, copy-paste |
| **Examples** | Real use cases, not contrived |
| **Docs link** | More detail available |
| **Contributing** | Community welcome |

### Repository Optimization

| Element | Best Practice |
|---------|--------------|
| **Description** | 100 chars max, keyword-rich |
| **Topics** | 5-10 relevant tags for discoverability |
| **Website** | Link to docs or landing page |
| **Releases** | Semantic versioning, changelogs |
| **Issues** | Templates for bugs/features |
| **Discussions** | Enable for community Q&A |
| **Sponsors** | Enable if you want funding |

### Issue & PR Templates

**Bug report template:**

```markdown
---
name: Bug Report
about: Report a bug to help us improve
---

## Bug Description
[Clear description]

## Steps to Reproduce
1.
2.
3.

## Expected Behavior
[What should happen]

## Actual Behavior
[What actually happens]

## Environment
- OS:
- Node version:
- Package version:

## Additional Context
[Screenshots, logs, etc.]
```

**Feature request template:**

```markdown
---
name: Feature Request
about: Suggest an idea for this project
---

## Problem
[What problem does this solve?]

## Proposed Solution
[How would you like it to work?]

## Alternatives Considered
[Other approaches you've thought about]

## Additional Context
[Examples, mockups, etc.]
```

---

## Community Building

### Community Spaces

| Platform | Best For | Setup Effort |
|----------|----------|--------------|
| **GitHub Discussions** | Q&A, announcements | Low |
| **Discord** | Real-time chat, community feel | Medium |
| **Slack** | Enterprise communities | Medium |
| **Forum (Discourse)** | Async, searchable discussions | High |

Start with GitHub Discussions. Add a chat space only when user needs and moderation capacity justify it.

### Community Principles

| Principle | Implementation |
|-----------|----------------|
| **Be responsive** | Respond to issues within 48 hours (even if just "looking into it") |
| **Celebrate contributions** | Thank every contributor publicly |
| **Be transparent** | Share roadmap, explain decisions |
| **Set expectations** | Clear SLA for maintainer response |
| **Welcome newcomers** | "good first issue" labels, mentorship |

### Contributor Funnel

```
User → Star → Issue → PR → Regular Contributor → Maintainer
```

Optimize each transition:

| Transition | How to Improve |
|------------|----------------|
| User → Star | Great README, visible value |
## Referências complementares

Material extenso em `references/extended.md` (carregar `[Sob demanda]`).
