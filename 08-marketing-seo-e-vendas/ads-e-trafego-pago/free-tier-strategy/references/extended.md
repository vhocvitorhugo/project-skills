# Conteúdo modularizado

- Move to production
- Need uptime SLA
- Require compliance
- Want premium support

### Trigger Communication

**Bad: Nagging**
```
[Popup every login]
Upgrade to Pro! 50% off this week only!
[Dismiss] [Upgrade]
```

**Good: Contextual**
```
[When approaching limits]
You're at 85% of your free tier API calls.
Your current usage suggests you'll hit the limit in 3 days.

[View usage] [Explore plans]
```

**Better: Helpful**
```
[When adding 4th team member]
Free tier includes 3 team members.

To add more collaborators, upgrade to Team ($25/user/mo).
This includes: [benefits relevant to teams]

[Not now - stay with 3] [Upgrade to Team]
```

### Timing Principles

1. **Respect hard caps** - Warn early and offer export/read-only access where feasible; stop chargeable operations at a disclosed hard limit unless paid usage is authorized.
2. **Warn before limits** - 70%, 85%, 95% notifications
3. **Explain the trigger** - "You're seeing this because..."
4. **Offer alternatives** - Not just "upgrade or suffer"
5. **Remember choices** - Don't repeat dismissed prompts daily

## Open Source + Commercial Models

### The Open Core Model

```
Open Source (MIT/Apache)          Commercial
─────────────────────────────────────────────────
Self-hosted core                  Cloud hosting
Community support                 Priority support
Standard features                 Enterprise features (SSO, audit)
                                  Compliance and SLAs
```

### Making Open Core Work

**Clear boundary:**
Developers should know exactly what's open source and what's commercial.

**Good example (GitLab):**
- Community Edition: Complete Git platform
- Enterprise Edition: Advanced security, compliance
- SaaS: Managed hosting with CE or EE features

**Open source must be useful:**
The open source version should be genuinely useful, not crippled. Developers will notice and resent "open-source-washing."

### Commercialization Strategies

**Cloud vs self-hosted:**
- Open source: Self-host for free
- Commercial: Managed cloud hosting
- Example: Plausible, Metabase, Supabase

**Enterprise features:**
- Open source: Complete for individual/small team
- Commercial: SSO, audit logs, compliance
- Example: GitLab, Sourcegraph

**Support and SLA:**
- Open source: Community support
- Commercial: Priority support, uptime SLA
- Example: Most open source databases

### Community Relationship

**Do:**
- Contribute genuinely to open source
- Accept community contributions
- Maintain transparency about commercial decisions
- Offer free commercial tier for open source projects

**Don't:**
- Relicense or change terms suddenly (see HashiCorp, Redis, Elastic)
- Compete with community-built features by commercializing them
- Use open source primarily as marketing
- Ignore community feedback on commercial boundaries

## Pricing Page Communication

### Show Limits Clearly

```
Free                    Pro ($29/mo)           Enterprise
─────────────────────────────────────────────────────────
10,000 API calls        100,000 API calls      Unlimited
1GB storage             50GB storage           Unlimited
3 team members          25 team members        Unlimited
Community support       Email support          Priority + SLA
```

### FAQ Free Tier Questions

Every pricing page needs:
- "Is the free tier actually free forever?"
- "What happens when I hit limits?"
- "Can I use free tier for commercial projects?"
- "Do I need a credit card for free tier?"

### Pricing Page Examples

**Excellent: Vercel**
- Clear free tier description
- Per-feature limit comparison
- Usage calculator
- "Hobby" framing (not "limited")

**Excellent: Supabase**
- Generous free tier prominent
- Clear limit numbers
- Feature comparison table
- Open source status visible

## Examples: Model Hypotheses to Test

- Transaction-based charging can align fees with realized usage, but is paid usage rather than a universally free tier. Verify country, payment method and product-specific fees before budgeting.
- A free shared database may support learning, but storage, availability, backups and inactivity behavior need explicit limits; it does not imply every feature is included.
- A CDN free plan can support eligible sites, but bandwidth statements must include product and acceptable-use restrictions.
- A search free plan needs separate record, operation and throughput limits; never assume one number covers all usage.

Measure activation, paid conversion, retention, free-user support cost and abuse-adjusted gross margin by cohort before claiming a model works.

## Examples: Free Tier Problems

### Anti-Pattern: The Hidden Trial

"Free tier" that expires after 90 days of inactivity, or reduces limits after initial period.

### Anti-Pattern: The Feature Prison

Core features locked behind payment, making free tier useless for evaluation.

### Anti-Pattern: The Support Desert

Free users get AI chatbot only, can't access any human help even for bugs.

### Anti-Pattern: The Sudden Rug Pull

Previously free features moved behind paywall without grandfathering.

## Tools

### Usage Tracking and Limits

- **Lago** - Open source usage-based billing
- **Metronome** - Usage metering and billing
- **Orb** - Usage-based billing platform
- **Stripe Billing** - Metered billing support

### Feature Flags for Gating

- **LaunchDarkly** - Feature flag management
- **Flagsmith** - Open source alternative
- **PostHog** - Feature flags with analytics

### Analytics for Conversion

- **Amplitude** - Track free-to-paid conversion
- **Mixpanel** - Funnel analysis
- **ProfitWell** - SaaS metrics and pricing

## Related Skills

- `/devmarketing-skills/skills/usage-based-pricing` - Pricing models for developer tools
- `/devmarketing-skills/skills/developer-signup-flow` - Getting developers to free tier
- `/devmarketing-skills/skills/developer-onboarding` - Activating free tier users

## Limitations

- Use this skill only when the task clearly matches its upstream source and local project context.
- Verify commands, generated code, dependencies, credentials, and external service behavior before applying changes.
- Do not treat examples as a substitute for environment-specific tests, security review, or user approval for destructive or costly actions.
