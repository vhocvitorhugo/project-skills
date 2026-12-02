---
name: free-tier-strategy
description: "Design free tiers that convert to paid without creating resentment or abuse. Trigger phrases: free tier design, freemium model, free trial strategy, free tier limits, developer free plan, open source commercial, feature gating, upgrade triggers, free tier conversion"
risk: none
source: https://github.com/jonathimer/devmarketing-skills/tree/main/skills/free-tier-strategy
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



# Free Tier Strategy
## When to Use

Use this skill when you need design free tiers that convert to paid without creating resentment or abuse. Trigger phrases: free tier design, freemium model, free trial strategy, free tier limits, developer free plan, open source commercial, feature gating, upgrade triggers, free tier conversion.


Design free tiers that let developers build real things, demonstrate value, and convert naturally—without feeling like a trap or creating resentment.

## Overview

Developer tools need free tiers. Developers expect to try before they buy, and they expect the trial to be meaningful—not a 14-day timer or a feature-locked demo. But free tiers also need to sustain your business. Get this wrong in either direction: too restrictive kills adoption, too generous kills revenue.

The best free tiers feel generous to individual developers while naturally scaling into paid tiers as projects grow.

## Before You Start

Review the `/devmarketing-skills/skills/developer-audience-context` skill. Free tier design varies significantly based on whether you're targeting hobbyists, startups, or enterprises. Also understand your unit economics—what does each free user actually cost you?

## Free Tier vs Free Trial vs Freemium

### Definitions

**Free trial:** Time-limited full access (14 or 30 days)
- Best for: High-touch enterprise sales
- Worst for: Developer tools with self-serve motion

**Free tier:** Permanently free with usage/feature limits
- Best for: Developer tools with self-serve adoption
- Requires: Careful limit design

**Freemium:** Free tier plus premium features for payment
- Best for: Tools with clear hobby/pro distinction
- Requires: Obvious value in premium features

**Open core:** Free open source with commercial additions
- Best for: Infrastructure and platforms
- Requires: Active open source community

### Choosing Your Model

| Factor | Free Trial | Free Tier | Freemium | Open Core |
|--------|-----------|-----------|----------|-----------|
| Sales motion | High-touch | Self-serve | Self-serve | Mixed |
| Time to evaluate | Weeks | Months | Months | Unlimited |
| Conversion pressure | High | Low | Medium | None |
| Community building | Low | Medium | Medium | High |
| Support costs | High | Low | Medium | Variable |

**Treat a permanent free tier as a hypothesis, not a universal requirement.** Developers build side projects, evaluate tools for future use, and recommend tools to others—all of which require long-term free access.

## Usage Limits That Make Sense

### Good Limit Dimensions

**API calls/requests**
- Developers understand and can track
- Scales naturally with application growth
- Example: 10,000 requests/month

**Compute resources**
- Clear relationship to cost
- Predictable for developers
- Example: 500 build minutes/month

**Storage**
- Easy to understand
- Natural upgrade trigger as data grows
- Example: 1GB storage

**Seats/users**
- Makes sense for collaboration tools
- Natural upgrade for team growth
- Example: Up to 3 team members

### Bad Limit Dimensions

**Time-based trials disguised as free tiers**
- "Free tier expires after 90 days of inactivity"
- Creates anxiety and resentment

**Arbitrary feature combinations**
- "Free: 3 projects with 2 environments each, max 5 databases per environment, 100MB per database"
- Too complex to evaluate

**Limits that punish success**
- "Free up to 100 monthly active users"
- Your most successful free users hit limits fastest

### The Goldilocks Zone

Free tier limits should:
1. **Allow meaningful usage** - Build and run a real side project
2. **Cover hobbyist use cases** - Define a sustainable hobbyist allowance, with explicit cost and abuse caps
3. **Trigger on growth, not time** - Upgrades happen because projects succeed
4. **Be easy to predict** - Developers should know when they'll hit limits

### Example: Illustrative Limit Structure

A hypothetical developer service could offer 10,000 requests/month, 1 GB storage and three seats, with visible metering and a documented reset/overage policy. These are design examples, not current vendor entitlements. Before comparing vendors, verify the official pricing, acceptable-use and inactivity policies for the exact product, region and workload; do not present historical PlanetScale, Vercel or Supabase limits as current offers.

## Feature Gating Strategies

### The Free Features Principle

Free tiers should include everything needed to:
1. Evaluate the product thoroughly
2. Build and ship a real project
3. Operate in production at small scale

### Features to Keep Free

- Core functionality
- All integrations and SDKs
- Standard authentication
- Basic monitoring and logs
- Documentation and community support
- Development and testing environments

### Features to Gate Behind Paid Tiers

**Collaboration features:**
- Team members beyond the solo developer
- Advanced organization controls; preserve basic isolation and least privilege on every tier
- Extended audit-log retention; retain essential security events on every tier

**Scale and performance:**
- Higher rate limits
- More compute/storage
- Premium infrastructure (dedicated instances)

**Enterprise requirements:**
- SSO/SAML
- SLAs and uptime guarantees
- Priority support
- Compliance certifications
- Custom contracts

### Feature Gating Anti-Patterns

**Gating basic developer needs:**
```
Bad: Custom domains require paid plan
(Custom domains are table stakes)

Bad: CI/CD integration requires paid plan
(This is how developers deploy)

Bad: Environment variables limited on free
(This is basic functionality)
```

**Gating that breaks evaluation:**
```
Bad: "Advanced features" available for 7 days then locked
(Developers can't properly evaluate)

Bad: Production deploys require credit card
(Can't demonstrate to stakeholders)
```

## Avoiding "Free Tier Tax" Resentment

### What Creates Resentment

1. **Hidden degradation** - Free tier is slower, less reliable
2. **Feature removal** - Features moved from free to paid
3. **Surprise limits** - Hitting limits without warning
4. **Contemptuous messaging** - "Upgrade to unlock BASIC features"
5. **Support discrimination** - Free users treated as second-class

### Creating Positive Free Tier Experience

**Clear expectations:**
```
Free tier includes:
- Everything you need to build and launch
- No credit card required
- No time limits

Upgrade when you need:
- Team collaboration
- Higher usage limits
- Priority support
```

**Graceful limit handling:**
```
You've used 8,000 of 10,000 free API calls this month.

Options:
- Wait for reset on March 1st
- Upgrade to Pro ($29/mo) for 100,000 calls
- Request temporary limit increase (for launches)
```

**Honest feature comparisons:**
Don't artificially cripple free tier to make paid look better.

### The GitHub Model

GitHub's free tier evolution shows how to do this well:
1. Free private repos (previously paid)
2. Free CI/CD minutes for public repos
3. Free Copilot for open source maintainers
4. Generous free tier for organizations

This is a historical model illustration, not evidence that every cohort converts or that those entitlements remain current.

## Upgrade Triggers and Timing

### Natural Upgrade Triggers

**Growth triggers:**
- Hit usage limits (bandwidth, storage, API calls)
- Add team members
- Create more projects/environments
- Need more history/retention

**Maturity triggers:**
## Referências complementares

Material extenso em `references/extended.md` (carregar `[Sob demanda]`).
