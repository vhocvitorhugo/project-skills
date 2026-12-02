# Conteúdo modularizado

    "email": "developer@example.com",
    "name": "Jane Developer"
  }'
```

### Response
```json
{
  "id": "usr_123abc",
  "email": "developer@example.com",
  "name": "Jane Developer",
  "created_at": "2024-01-15T10:30:00Z"
}
```

### Errors
| Code | Meaning |
|------|---------|
| 400 | Invalid email format |
| 409 | Email already exists |
| 401 | Invalid or missing API key |
```

**Bad Example:**
```markdown
## POST /users

Parameters:
- email (string)
- name (string)
- org_id (string, optional)
- role (enum, optional)
- metadata (object, optional)
- ...

Returns a user object.
```

### Language-Specific Examples

Provide examples in languages your developers actually use:
- cURL (universal, always include)
- JavaScript/Node.js
- Python
- Go
- Ruby
- PHP
- Your most-used SDK languages

## Search Optimization for Docs

### Docs That Rank

Developer documentation can capture high-intent search traffic.

**Target Query Types:**
1. **Problem queries**: "how to send sms from node.js"
2. **Comparison queries**: "[your product] vs [competitor]"
3. **Integration queries**: "integrate [your product] with [popular tool]"
4. **Error queries**: "[specific error message]"

### SEO Fundamentals for Docs

**Page Titles:**
```
Good: "Send SMS with Node.js | Twilio Docs"
Bad: "Documentation - Messaging - SMS - Send"
```

**Meta Descriptions:**
```
Good: "Learn how to send SMS messages using Node.js and the
Twilio API. Includes code examples and troubleshooting tips."

Bad: "This page contains documentation for the SMS sending
functionality of our messaging product."
```

**URL Structure:**
```
Good: /docs/sms/send-messages/nodejs
Bad: /docs/section/3/page/27?lang=nodejs
```

### Internal Linking

Create a documentation web, not documentation silos:
- Link related concepts
- Link from reference to tutorials
- Link from tutorials to reference
- Cross-link between SDK docs

## Measuring Documentation Effectiveness

### Key Metrics

| Metric | What It Tells You |
|--------|------------------|
| Time on quickstart | Engagement (but also confusion) |
| Quickstart completion rate | Conversion effectiveness |
| Search → signup rate | Docs as acquisition channel |
| Support ticket deflection | Docs comprehensiveness |
| Page ratings/feedback | Content quality |
| Internal search queries | Content gaps |

### Feedback Loops

**Implement:**
- "Was this helpful?" on every page
- Internal search analytics (what are people searching for?)
- Support ticket analysis (what questions do docs fail to answer?)
- Developer interviews (what's confusing? What's missing?)

## Common Documentation Anti-Patterns

### The "Wall of Text"
**Problem**: Pages with no code, no structure, no visual breaks
**Fix**: Lead with code, use headers liberally, break up paragraphs

### The "Assumed Knowledge" Trap
**Problem**: Assuming developers know your terminology
**Fix**: Define terms on first use, link to glossary

### The "Everything Page"
**Problem**: One page trying to cover all use cases
**Fix**: Separate pages for distinct tasks, link between them

### The "Outdated Quickstart"
**Problem**: Quickstart code that no longer works
**Fix**: Automated testing of documentation code samples

### The "Hidden Prerequisites"
**Problem**: Discovering requirements mid-tutorial
**Fix**: All prerequisites at the top, with version numbers

## Tools

### Documentation Platforms
- **GitBook**: Good for smaller teams, nice defaults
- **ReadMe**: Interactive API docs, metrics built-in
- **Mintlify**: Modern, fast, good DX
- **Docusaurus**: Flexible, self-hosted, React-based
- **Notion**: Quick to set up, limited customization

### Code Sample Testing
- **Doctest**: Python code in docs
- **mdx-js**: JSX in markdown
- **Custom CI**: Run code samples as tests

### Search and Analytics

Deploy analytics or session recording only within authorized scope, with required consent, retention and sensitive-field exclusion. A tool listing is not a recommendation to transmit private developer activity.
- **Algolia DocSearch**: Free for open source, powerful
- **Google Analytics**: Basic traffic metrics
- **FullStory/Hotjar**: Session recording, heatmaps
- **Internal search analytics**: What are devs searching for?

## Related Skills

- **api-onboarding**: Optimize the complete first API call experience
- **sdk-dx**: Create SDKs that make your docs simpler
- **developer-sandbox**: Interactive environments that complement docs
- **technical-content-strategy**: Broader content strategy including docs
- **developer-audience-context**: Understanding who you're writing for

## Limitations

- Use this skill only when the task clearly matches its upstream source and local project context.
- Verify commands, generated code, dependencies, credentials, and external service behavior before applying changes.
- Do not treat examples as a substitute for environment-specific tests, security review, or user approval for destructive or costly actions.
