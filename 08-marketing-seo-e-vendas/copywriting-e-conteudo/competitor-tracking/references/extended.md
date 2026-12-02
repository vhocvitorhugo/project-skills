# Conteúdo modularizado

**Review cadence:**
- Major competitors: monthly review
- Minor competitors: quarterly review
- Emerging competitors: as needed

## Responding to Competitor Moves

### When to Respond

**Always respond:**
- Competitor makes false claims about you
- Competitor targets your specific customers
- Major market shift that affects positioning

**Consider responding:**
- Competitor launches feature you have
- Competitor enters your core market
- Competitor's crisis creates opportunity

**Usually don't respond:**
- Minor feature parity announcements
- Competitor's internal issues (unless affects their customers)
- Petty competitive shots

### Response Playbooks

**Feature launch response:**
1. Assess: Do we have parity? Better? Gap?
2. Internal communication to sales/support
3. Update battlecards if needed
4. Consider content response (blog, comparison page update)
5. Monitor developer conversations for context

**Pricing change response:**
1. Analyze impact on competitive positioning
2. Update pricing comparison materials
3. Brief sales team
4. Consider if pricing adjustment needed
5. Monitor churn/acquisition impact

**Crisis opportunity response:**
1. Don't be sleazy or pile on
2. Be helpful to affected users if appropriate
3. Create migration content if there's genuine demand
4. Let your product speak for itself

## Tools

### Social Listening

Use monitoring tools to set up alerts for these patterns:
- Competitor sentiment overview (last 30 days, by sentiment)
- Churn signals: "alternative OR migrating OR switching" + competitor name
- Feature gaps: "wish OR need OR missing" + competitor name
- Comparison mentions: "[competitor] vs"

### Other Tools

**GitHub Monitoring:**
```bash
# Track competitor repo activity
gh api repos/[competitor]/[repo] --jq '.stargazers_count, .open_issues_count'

# Search for competitor mentions in issues
gh search issues "[competitor]" --limit 50
```

**npm/PyPI Monitoring:**
- Track download trends for competitor packages
- Monitor version release frequency
- Watch for new packages in their ecosystem

**Archive.org:**
- Track historical changes to competitor websites
- Document pricing changes over time
- Capture positioning shifts

**LinkedIn/Careers:**
- Track hiring patterns
- Identify strategic direction from job postings
- Monitor team growth signals

## Related Skills

- **developer-listening** - Broader monitoring beyond just competitors
- **alternatives-pages** - Turn competitive intelligence into content
- **positioning** - Differentiate based on competitive insights

## Limitations

- Use this skill only when the task clearly matches its upstream source and local project context.
- Verify commands, generated code, dependencies, credentials, and external service behavior before applying changes.
- Do not treat examples as a substitute for environment-specific tests, security review, or user approval for destructive or costly actions.
