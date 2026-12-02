# Conteúdo modularizado


## Interactive Documentation

Let developers make API calls without leaving the browser.

### "Try It" Functionality

**Essential Features:**
- Authenticated with short-lived, least-privilege sandbox credentials; never expose server secrets
- Pre-filled with working example data
- Editable request parameters
- Real API responses (not mocked)
- Copy as cURL/code option

**Implementation:**
```html
<div class="api-explorer">
  <h3>Try it: Send a Message</h3>

  <div class="request-editor">
    <label>To Phone Number</label>
    <input type="text" value="+15551234567" />

    <label>Message Body</label>
    <textarea>Hello from the API Explorer!</textarea>

    <button onclick="sendRequest()">Send Request</button>
  </div>

  <div class="response-viewer">
    <h4>Response</h4>
    <pre><code id="response"></code></pre>
  </div>
</div>
```

### Interactive Docs Tools

**OpenAPI-Based:**
- Swagger UI
- Redoc
- Stoplight Elements

**Custom Platforms:**
- ReadMe.io
- Postman Published Docs
- Custom React components

### Interactive Examples

Go beyond single requests:

```markdown
## Interactive Tutorial: Send Your First Message

### Step 1: Check your balance
<api-explorer endpoint="GET /account/balance" />

### Step 2: Send a message
<api-explorer endpoint="POST /messages"
  body='{"to": "+15551234567", "body": "Hello!"}' />

### Step 3: Check message status
<api-explorer endpoint="GET /messages/{id}"
  params='{"id": "{{previous.id}}"}' />
```

## Common Failure Points

### Failure Point Analysis

Track where developers fail and why:

```javascript
// Instrument error events
api.on('request_error', (error, request) => {
  analytics.track('api_error', {
    error_type: error.type,
    error_code: error.code,
    endpoint: request.endpoint,
    time_since_signup: timeSinceSignup(),
    is_first_call: isFirstCall()
  });
});
```

### Most Common First-Call Failures

**1. Authentication Errors**
```
Problem: Wrong key, malformed header, missing auth
Fix:
- Clearer error messages: "API key should start with 'sk_test_'"
- Copyable examples that reference secret environment variables
- Auth header format shown with example
```

**2. Request Format Errors**
```
Problem: Wrong content type, malformed JSON, missing fields
Fix:
- Accept flexible content types on simple endpoints
- Return specific field-level errors
- Show exactly what was expected vs. received
```

**3. Environment/Setup Errors**
```
Problem: SDK not installed, wrong SDK version, missing dependencies
Fix:
- Version-specific installation instructions
- Compatibility matrix clearly visible
- Quick environment check script
```

**4. Rate Limiting**
```
Problem: Aggressive rate limits during exploration
Fix:
- Documented sandbox limits with predictable retry guidance
- Clear rate limit errors with retry-after
- Keep abuse protection for failed authentication and malformed-request floods
```

**5. Networking Errors**
```
Problem: Firewall, proxy, SSL issues
Fix:
- Connectivity test endpoint
- Clear networking troubleshooting guide
- Alternative ports/protocols if possible
```

### Error Recovery Flows

Design error messages that recover the onboarding:

```json
{
  "error": {
    "type": "authentication_error",
    "message": "Invalid API key provided",
    "code": "invalid_api_key",
    "recovery": {
      "steps": [
        "Check that your API key starts with 'sk_test_' or 'sk_live_'",
        "Ensure there are no extra spaces or newlines",
        "Generate a new key at https://dashboard.example.com/keys"
      ],
      "docs": "https://docs.example.com/authentication",
      "support": "https://support.example.com/auth-issues"
    }
  }
}
```

## The First-Call Experience Audit

### Audit Checklist

Perform this audit quarterly (or after any onboarding changes):

**As a New Developer:**
- [ ] Create a new account (use a fresh browser/incognito)
- [ ] Time how long until you have a working API key
- [ ] Follow the quickstart exactly as written
- [ ] Make your first API call
- [ ] Record total time and every friction point

**Questions to Answer:**
- How many clicks from homepage to first API call?
- How many pages/tabs did you need open?
- What did you have to figure out that wasn't explained?
- Where did you get stuck or confused?
- What would have made you give up?

### Friction Point Scoring

| Friction | Impact | Priority |
|----------|--------|----------|
| Must verify email before API key | Context-dependent | Test a safe demo alternative before removing verification |
| API key buried in settings | High | Fix immediately |
| No copy button on code examples | Medium | Fix this quarter |
| Quickstart assumes specific OS | Medium | Fix this quarter |
| Example uses unsupported SDK version | Assess security/compatibility | Update promptly if unsafe or broken |

## Onboarding Optimization Framework

### Step 1: Measure Current State
- Instrument TTFAC tracking
- Run first-call audit with 5 developers
- Identify top 3 drop-off points

### Step 2: Reduce Steps
- Can any step be eliminated entirely?
- Can any step be deferred until later?
- Can multiple steps be combined?

### Step 3: Accelerate Remaining Steps
- Pre-fill everything possible
- Provide copy buttons everywhere
- Show progress and next steps

### Step 4: Recover Failures
- Improve error messages
- Add inline troubleshooting
- Provide live support for stuck developers

### Step 5: Measure and Iterate
- Track TTFAC improvements
- A/B test onboarding changes
- Regular audits with real developers

## Tools

### Onboarding Analytics
- **Amplitude/Mixpanel**: Event tracking and funnels
- **FullStory/Hotjar**: Session recording
- **Custom dashboards**: TTFAC metrics

### Interactive Docs
- **ReadMe.io**: Full-featured developer hub
- **Stoplight**: OpenAPI-powered docs
- **Redocly**: API documentation platform
- **Custom**: Build with React/Vue

### Testing
- **Ghost Inspector**: Automated onboarding testing
- **Checkly**: API monitoring and testing
- **k6**: Load testing of onboarding flows

## Related Skills

- **docs-as-marketing**: Quickstart documentation
- **sdk-dx**: SDK that reduces onboarding complexity
- **developer-sandbox**: The playground developers onboard with
- **developer-audience-context**: Understanding your onboarding audience
- **developer-metrics**: Measuring onboarding success

## Limitations

- Use this skill only when the task clearly matches its upstream source and local project context.
- Verify commands, generated code, dependencies, credentials, and external service behavior before applying changes.
- Do not treat examples as a substitute for environment-specific tests, security review, or user approval for destructive or costly actions.
