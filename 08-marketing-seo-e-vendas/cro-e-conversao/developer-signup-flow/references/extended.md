# Conteúdo modularizado

## Progressive Profiling

### What to Collect and When

**Signup (OAuth only):**
- Name, email, avatar (from OAuth)

**First session (optional, in-context):**
- Primary use case (one click)
- Preferred language (inferred or one click)

**After first API call:**
- Company name (for enterprise features)
- Team size (for collaboration features)

**After hitting free tier limits:**
- Phone number (for billing)
- Billing address (for invoicing)

**After upgrade:**
- Full company profile (for account management)
- Industry/vertical (for case studies)

### Making Progressive Profiling Feel Natural

**Bad: Random popup**
```
[Popup after 3 days]
Help us serve you better!
Company: ___
Role: ___
Team size: ___
How did you hear about us: ___
```

**Good: Contextual ask**
```
[When developer invites first team member]
To set up your team workspace, what should we call it?
Company/Team name: ___

[When developer hits rate limit]
To increase your rate limit, we need to verify your account:
Phone: ___
```

## Measuring Signup Conversion

### Primary Metrics

**Signup start rate**
- Visitors who click "Sign up" or "Get started"
- Benchmark: 5-15% of landing page visitors

**Signup completion rate**
- Users who complete OAuth or form submission
- Benchmark: 70-90% of signup starts (for OAuth)
- Benchmark: 30-50% of signup starts (for forms)

**Time to signup**
- Seconds from signup click to dashboard
- Benchmark: <30 seconds for OAuth, <60 seconds for forms

### Activation Metrics (Post-Signup)

**API key copy rate**
- Users who copy their API key
- Benchmark: 60-80% within first session

**First API call rate**
- Users who make at least one API call
- Benchmark: 30-50% within first 24 hours

**Time to first API call**
- Minutes from signup to first API call
- Benchmark: <10 minutes for well-designed onboarding

### Funnel Analysis

Track the complete funnel:
```
Landing page visitors: 10,000
├── Clicked signup: 1,000 (10%)
├── Completed signup: 800 (80% of clicks)
├── Copied API key: 600 (75% of signups)
├── First API call: 300 (50% of key copies)
└── Second day return: 150 (50% of first call)
```

Identify where developers drop off and why:
- OAuth permission screen abandonment
- Email verification delays
- Confused by dashboard
- Can't find API key
- First API call failed

### A/B Testing Priorities

Test in this order (highest impact first):
1. Number of OAuth options shown
2. Form field count
3. Email verification timing
4. API key placement on dashboard
5. Default quickstart language
6. Welcome email timing

The numeric benchmarks above are illustrative planning targets, not sourced industry measurements.

## Examples from Real Developer Tools

### Illustrative Signup Pattern: Vercel-style

1. "Continue with GitHub" dominates
2. OAuth completes in one click
3. Immediate dashboard with import options
4. No questions asked
5. First deploy possible within 60 seconds

### Illustrative Signup Pattern: Stripe-style

1. Email-based but minimal
2. No email verification before dashboard
3. Test API keys visible immediately
4. Guided setup optional
5. Clear test vs production modes

### Poor Signup: [Common Patterns to Avoid]

- "Complete your profile" blocking dashboard access
- Email verification required before seeing anything
- Required company name and team size
- Mandatory phone verification
- "Create your first project" wizard that can't be skipped
- API keys hidden behind multiple navigation clicks

## Tools

### Analytics and Testing

- **Amplitude/Mixpanel** - Funnel analysis and cohort tracking
- **LaunchDarkly/Split** - A/B testing OAuth flows
- **FullStory/LogRocket** - Session replay for signup debugging
- **Customer.io/Intercom** - Onboarding email sequences

### Authentication Providers

- **Auth0** - Full-featured but adds complexity
- **Clerk** - Developer-focused, good defaults
- **WorkOS** - Enterprise SSO when you need it
- **Supabase Auth** - Simple, open source option
- **Firebase Auth** - Good for mobile-first

### API Key Management

- **Unkey** - API key management as a service
- **Custom** - Most developer tools build their own

## Related Skills

- `/devmarketing-skills/skills/developer-onboarding` - What happens after signup
- `/devmarketing-skills/skills/developer-audience-context` - Understanding who's signing up
- `/devmarketing-skills/skills/free-tier-strategy` - What they're signing up for

## Limitations

- Use this skill only when the task clearly matches its upstream source and local project context.
- Verify commands, generated code, dependencies, credentials, and external service behavior before applying changes.
- Do not treat examples as a substitute for environment-specific tests, security review, or user approval for destructive or costly actions.
