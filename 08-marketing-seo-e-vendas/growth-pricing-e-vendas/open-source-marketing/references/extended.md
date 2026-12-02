# Conteúdo modularizado

| Star → Issue | Clear issue templates, welcoming tone |
| Issue → PR | "good first issue" labels, CONTRIBUTING.md |
| PR → Regular | Quick review, encouraging feedback |
| Regular → Maintainer | Trust, shared ownership |

---

## Contributor Experience

### CONTRIBUTING.md Essentials

```markdown
# Contributing to [Project]

First off, thanks for considering contributing! ❤️

## Quick Start

1. Fork the repo
2. Clone your fork
3. Install dependencies: `npm install`
4. Create a branch: `git checkout -b my-feature`
5. Make your changes
6. Run tests: `npm test`
7. Commit: `git commit -m "Add my feature"`
8. Push: `git push origin my-feature`
9. Open a Pull Request

## Development Setup

[Detailed setup instructions]

## Code Style

- We use [Prettier/ESLint config]
- Run `npm run lint` before committing
- [Other conventions]

## Commit Messages

We follow [Conventional Commits](https://conventionalcommits.org/):
- `feat: add new feature`
- `fix: resolve bug`
- `docs: update readme`
- `chore: update dependencies`

## Pull Request Process

1. Update docs if needed
2. Add tests for new features
3. Ensure CI passes
4. Get one approval

## Good First Issues

Look for issues labeled `good first issue` — these are great starting points!

## Questions?

Open a Discussion or reach out on Discord.
```

### "Good First Issue" Strategy

Create genuinely approachable issues:

| Good | Not Good |
|------|----------|
| "Add TypeScript types for X function" | "Refactor the entire codebase" |
| "Fix typo in README" | "Performance optimization" |
| "Add test for Y method" | "Debug intermittent CI failure" |
| "Update dependency Z" | "Implement feature from RFC" |

For each good first issue:
- Explain context and why it matters
- Link to relevant code files
- Describe expected outcome
- Offer to help in comments

---

## Launch Strategies

### Pre-Launch Checklist

| Task | Done? |
|------|-------|
| README polished | ☐ |
| Quick start works | ☐ |
| Docs exist | ☐ |
| 3+ examples/demos | ☐ |
| Tests passing | ☐ |
| License chosen | ☐ |
| CONTRIBUTING.md | ☐ |
| Issue templates | ☐ |
| Social preview image | ☐ |
| 5-10 GitHub topics | ☐ |

### Launch Day Playbook

**Timeline:**

| Time | Action |
|------|--------|
| **Day before** | Final README review, prep all posts |
| **Launch morning** | HN post at a time you can support; test timing with your audience |
| **+1 hour** | Twitter thread |
| **+2 hours** | Reddit post to relevant subreddits |
| **Throughout day** | Respond to all comments/questions |
| **End of day** | Thank everyone, share metrics |

### Platform-Specific Tactics

**Hacker News:**
- Title: Descriptive, no hype ("Show HN: X — a Y for Z")
- First comment: Explain motivation, tech decisions
- Be available to respond for hours
- Don't ask for upvotes (instant death)

**Reddit:**
- Find 2-3 relevant subreddits (not just r/programming)
- Read the rules first
- Be a community member, not a marketer
- Share genuinely useful context

**Twitter/X:**
- Thread format: Problem → Solution → Demo → Link
- Include GIF/video
- Tag relevant accounts (framework authors, etc.)
- Share builds-in-public journey

**Dev.to / Hashnode:**
- Write a "Why I Built This" article
- Technical depth, personal story
- Cross-post from your blog

### Post-Launch

| Week | Focus |
|------|-------|
| **Week 1** | Respond to all feedback, fix bugs |
| **Week 2** | Blog post: "What I learned from launch" |
| **Week 3** | Start regular updates, ship new feature |
| **Month 1** | Community building, contributor docs |
| **Ongoing** | Consistent presence, regular releases |

---

## Sustainable Growth

### Growth Tactics

| Tactic | Effort | Impact | Timeline |
|--------|--------|--------|----------|
| **SEO-optimized docs** | Medium | High | 3-6 months |
| **Integration tutorials** | Medium | High | 1-2 months |
| **Conference talks** | High | Medium | 3-6 months |
| **Comparison content** | Low | Medium | 1-2 months |
| **Guest blog posts** | Medium | Medium | 1-2 months |
| **Newsletter features** | Low | Low-Medium | 2-4 weeks |
| **Twitter presence** | Medium | Medium | Ongoing |

### Content Strategy for OSS

| Content Type | Purpose |
|--------------|---------|
| **"Why we built X"** | Launch story, motivation |
| **"X vs Y vs Z"** | Capture comparison searches |
| **"Migrating from Y to X"** | Convert competitor users |
| **"X + [Popular Tool]"** | Capture integration searches |
| **"How We Use X at [Company]"** | Social proof, real use case |
| **"X Performance Benchmarks"** | Technical credibility |

### Avoiding Burnout

| Risk | Mitigation |
|------|------------|
| **Overwhelming issues** | Set response SLA expectations |
| **Feature demands** | Public roadmap, RFC process |
| **Solo maintenance** | Actively recruit co-maintainers |
| **Always-on pressure** | Scheduled "office hours" vs. 24/7 |
| **Negative feedback** | Code of conduct, moderation |

---

## Metrics That Matter

### Vanity vs. Value

| Vanity Metric | Value Metric |
|---------------|--------------|
| Stars | Active issues + PRs |
| Forks | Returned contributors |
| Downloads | Weekly active users |
| Twitter followers | Community engagement |

### What to Track

| Metric | Where to Find It |
|--------|------------------|
| **Stars over time** | GitHub Insights, Star History |
| **Clones** | GitHub Traffic |
| **Referrers** | GitHub Traffic |
| **npm downloads** | npm-stat.com |
| **Community size** | Discord/Slack member count |
| **Contributor count** | GitHub Insights |
| **Issue response time** | Manual tracking |

---

## Tools

| Tool | Use Case |
|------|----------|
| **[Octolens](https://octolens.com)** | Monitor mentions of your project across GitHub, HN, Reddit, Twitter, and Stack Overflow. Track competitor projects. Find contributors asking questions. |
| **Star History** | Track star growth over time |
| **npm-stat** | Download statistics |
| **GitHub Traffic** | Views, clones, referrers |
| **Shields.io** | Dynamic badges |
| **All Contributors** | Recognize all contributors |
| **Probot** | Automate GitHub workflows |

---

## Related Skills

- `developer-audience-context` — Know who your users are
- `community-building` — Build Discord/Slack community
- `devrel-content` — Create supporting content
- `developer-advocacy` — Conference talks, podcasts
- `hacker-news-strategy` — Launch and engage on HN

## Limitations

- Use this skill only when the task clearly matches its upstream source and local project context.
- Verify commands, generated code, dependencies, credentials, and external service behavior before applying changes.
- Do not treat examples as a substitute for environment-specific tests, security review, or user approval for destructive or costly actions.
