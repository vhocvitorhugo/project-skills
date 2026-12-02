# Conteúdo modularizado

      "Phase": { "type": "string" },
      "Review Date": { "type": "string", "format": "date" },
      "Status": { "type": "string" },
      "Notes": { "type": "string" }
  },
  "required": [
      "Service Name",
      "Purpose",
      "Criticality",
      "Owner",
      "Environment",
      "Monitored From",
      "SLI Definition",
      "SLO Target",
      "Log Source",
      "Alert Channel",
      "Severity",
      "Alert Threshold",
      "Data Handled",
      "Deployment Method",
      "Phase",
      "Status"
  ]
}
```

```markdown
| CSV column | Notion property | Set after import |
|---|---|---|
| Service ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
| Service Name | Title | Use as the database title |
| Purpose | Text | Leave as Text. What the business loses if this stops. Not a technical description |
| Criticality | Select (add options after import) | Convert to Select, add options: "Low", "Medium", "High", "Critical". Critical means the business stops earning |
| Owner | Text | Leave as Text. A named person. A service with no owner is unmonitored in practice |
| Environment | Select (add options after import) | Convert to Select, add options: "Production", "Staging", "Development". Monitoring a staging URL and calling it uptime is a common and expensive mistake |
| Monitored From | Text | Leave as Text. Where the check runs. It must not run on the thing it is checking |
| SLI Definition | Text | Leave as Text. The measurement in plain words - "public booking page answers in under 2 seconds for 95% of requests" |
| SLO Target | Text | Leave as Text. The number and the window, e.g. "99.5% monthly". A target nobody has ever met is a target that gets deleted |
| Dashboard URL | Text | Leave as Text. Blank until a dashboard exists, which is the correct state in phase 1 |
| Log Source | Text | Leave as Text. Where the logs are today, including "none - not collected" |
| Alert Channel | Text | Leave as Text. The specific route: which email, which SMS, which app. "Alerts" is not a channel |
| Severity | Select (add options after import) | Convert to Select, add options: "Info", "Warning", "Critical". Only Critical should page a human outside working hours |
| Alert Threshold | Text | Leave as Text. The condition that fires, written so it is unambiguous and testable |
| Runbook URL | Text | Leave as Text. Blank is a finding, not a formatting gap. An alert with no runbook must not ship |
| Escalation Path | Text | Leave as Text. Who is woken first, then who, then who gives up and calls the host |
| Monthly Cost Estimate | Number | Convert to Number, two decimal places. An estimate against a ceiling, in the business's own currency |
| Data Handled | Select (add options after import) | Convert to Select, add options: "None", "Personal data", "Payment card details", "Health data", "Credentials or secrets", "Business confidential", "Public only". Drives the log retention and access rules |
| Deployment Method | Text | Leave as Text. How a change reaches this service, and by whom |
| Dependencies | Text | Leave as Text. What this needs to work. "None" is a valid and worth recording answer |
| Phase | Select (add options after import) | Convert to Select, add options: "1 - core", "2 - deepen", "3 - optional", "Sunset". The affordability control |
| Review Date | Date | Convert to Date. When the alerts, the target and the cost are re-examined |
| Status | Select (add options after import) | Convert to Select, add options: "Not started", "In progress", "Blocked", "Done", "Cancelled" |
| Notes | Text | Leave as Text |
```

The rows above are documentation examples only. Emit empty templates unless the user explicitly requests examples. `Dashboard URL` and `Runbook URL` read `Not yet
created` rather than a plausible-looking link, because a dead or wrong link in a runbook
column is worse than an obvious gap.

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Service ID | `id` | `BIGINT PRIMARY KEY` | `integer` | Text or Notion auto-ID | (blank) |
| 2 | Service Name | `text` | `VARCHAR(100)` | `string` | Title | *(blank)* |
| 3 | Purpose | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 4 | Criticality | `select` | `VARCHAR(50)` | `string` | Select | High |
| 5 | Owner | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 6 | Environment | `select` | `VARCHAR(50)` | `string` | Select | Production |
| 7 | Monitored From | `text` | `VARCHAR(100)` | `string` | Text | *(blank)* |
| 8 | SLI Definition | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 9 | SLO Target | `text` | `VARCHAR(50)` | `string` | Text | 99.5% monthly |
| 10 | Dashboard URL | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 11 | Log Source | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 12 | Alert Channel | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 13 | Severity | `select` | `VARCHAR(50)` | `string` | Select | Critical |
| 14 | Alert Threshold | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 15 | Runbook URL | `text` | `VARCHAR(255)` | `string` | Text | *(blank)* |
| 16 | Escalation Path | `long_text` | `TEXT` | `string` | Text | *(blank)* |
| 17 | Monthly Cost Estimate | `number` | `NUMERIC(10,2)` | `number` | Number | (blank) |
| 18 | Data Handled | `select` | `VARCHAR(255)` | `string` | Select | Personal data |
| 19 | Deployment Method | `text` | `VARCHAR(100)` | `string` | Text | *(blank)* |
| 20 | Dependencies | `long_text` | `TEXT` | `string` | Text | None |
| 21 | Phase | `select` | `VARCHAR(50)` | `string` | Select | 1 - core |
| 22 | Review Date | `date` | `DATE` | `string, format: date` | Date | *(blank)* |
| 23 | Status | `select` | `VARCHAR(50)` | `string` | Select | Not started |
| 24 | Notes | `long_text` | `TEXT` | `string` | Text | *(blank)* |

For each SLI specify eligible events, good-event predicate, denominator, source, measurement window, missing-data behavior and exclusions. A monthly percentage without these is not reproducible. Record currency/billing scope for estimates; unknown numeric values are blank/omitted/NULL. SQL timestamp defaults do not maintain `updated_at`. Approved synthetic checks must not charge customers, reserve real inventory or send unintended messages.

## Select Options

**Criticality** - what the business loses. `Critical` means the business stops earning, not
that the service is technically important. A search index that goes down is `Low`; a
checkout that goes down is `Critical`.

```
Low | Medium | High | Critical
```

**Environment** - and the mistake this prevents: monitoring a staging URL and reporting it
as uptime. Production and nonproduction need different urgency and recipients; a failing staging/recovery control can warrant a working-hours alert.

```
Production | Staging | Development
```

**Severity** - the difference between a notification and a woken person. Only `Critical`
should reach a human outside working hours, because a `Warning` that pages at 3am trains
the on-call to ignore the channel.

```
Info | Warning | Critical
```

**Data Handled** - this is not documentation, it is an instruction. `Payment card details`,
`Health data` and `Credentials or secrets` change the log retention period, who may read
the logs, and whether the logs may be shipped to a third-party service at all.

```
None | Personal data | Payment card details | Health data | Credentials or secrets | Business confidential | Public only
```

**Phase** - the field that keeps this affordable. Phase 1 is what catches the worst failure
and is read. Nothing enters phase 2 until phase 1 is being read and acted on; a plan that
ships all phases at once is a plan nobody maintains.

```
1 - core | 2 - deepen | 3 - optional | Sunset
```

**Status** - `Blocked` is the honest value whenever something depends on a person, a
contract or a decision that has not happened.

```
Not started | In progress | Blocked | Done | Cancelled
```

## Relations

- `Dependencies` names other rows in this table. A cycle here is a design smell, not an
  error, and it is worth finding deliberately.
- `Log Source` and `Data Handled` point at the data and access rules in
  `data-privacy-controls` (`me-ops-system-builder`). Confirm the join before making it
  live; a third-party log destination is a data transfer.
- `Runbook URL` points at `runbook-playbook` in the engineering pack. Blank there and blank
  here is the same finding.

## Examples

**Prompt**

```
We run a booking site on a VPS. Last month it was down for a whole Sunday and we only
found out on Monday from a customer. We want to know if it goes down, and we do not know
what we should be paying for all this.
```

**Context first** - one question per message, nothing already answered:

> **Q:** What breaks for the business if the site or app is down for one hour, and who
> would notice first - a customer, a member of staff, or an automated system?
> **A:** The booking form. A customer, obviously.
>
> **Q:** What is actually running today, and who set it up?
> **A:** A VPS with the site on it, set up by an agency we no longer deal with.
>
> **Q:** Roughly how many visitors or bookings a day?
> **A:** Maybe 20 bookings. It is much busier in December.
>
> **Q:** Is there anyone who could be on call, and at what hours?
> **A:** Me, evenings and weekends.
>
> **Q:** What is the current monthly spend, roughly, and the ceiling?
> **A:** Forty a month for the server. I would not want to spend much more than that.

**Recommended next step** - offered, not built:

> One external uptime check on the booking page, run from outside your provider, plus a
> check that a test booking actually completes. That catches the Sunday problem. Two
> alerts, both to your phone: the page unreachable for three checks running, and a test
> booking that fails. No dashboard, no log shipping, no tracing - the site does not earn
> that yet. A one-page runbook for each: what to check, how to restart it, and the agency
> number if it does not come back. December is your peak, so test it properly in November.
> Keep it near 40 a month, or you will pay more for storage than you do for the server.
>
> Workflow: Worst failure named → What must be measured, from outside → Baseline measured
> → Three signals with targets → Alerts with a channel and a runbook each → Costs
> estimated → Owner and review date set → Runbook rehearsed → Phase 2 only if phase 1 is
> being read
>
> Want the CSV, SQL DDL, JSON Schema and Notion mapping for this?

## Best Practices

- Build when requested; recommend and offer a build for advice-only requests.
- One question per message. A batched intake reads as a form and gets guessed at.
- Monitor from outside the thing you are monitoring. A check on the same host as the site
  reports the site healthy right up to the moment it is not.
- Monitor the transaction, not the server. A server can return 200 while the checkout throws
  an exception on every attempt, and no amount of CPU monitoring catches that.
- Measure the baseline before setting the target. An aspirational SLO needs an improvement plan; alert thresholds should track actionable user impact or error-budget burn rather than page for every historical gap.
- Three signals to start. Reachability, latency, and the business transaction. Resist the
  fourth until the first three are read.
- Only `Critical` pages a human. Everything else is a notification for working hours, or it
  is deleted. Alert fatigue is the normal end state of an unmaintained alerting setup.
- No alert without a runbook. Blank `Runbook URL` is a finding that blocks going live.
- Set the alert threshold in advance and test it. An alert that has never fired is an
  untested assumption.
- Track cost against a ceiling the business named. A plan with no ceiling becomes an
  invoice nobody predicted.
- Name an owner per service. A service with no owner is unmonitored in practice, whatever
  the dashboards say.
- Set a review date and honour it. Every quarter, review actionability, test coverage and ownership; an alert that never fired may still protect a rare critical failure. Tune or retire it based on evidence.
- Never log secrets, tokens, full card numbers, or unnecessary personal data. `Data
  Handled` exists to make that decision explicit before the logs are shipped anywhere.
- If logs go to a third-party service, that is a data transfer with its own agreement.
  Confirm it rather than assuming it is fine.
- Keep phase 1 small enough to maintain. An unmaintained 40-service plan is worse than a
  maintained three-service one.
- Derive all four artifacts from the field list in this file, never by hand.
- If the user requests an example row, keep it obviously fake so nobody imports it as a real service.

## Limitations

- This is a plan. It does not deploy anything, install an agent, open a dashboard, create an
  alert or read a log.
- It has no access to the business's infrastructure, so it cannot measure a baseline, read a
  metric, or verify an SLO. Every value in this table comes from the user.
- Costs are estimates by definition and depend on region, tier, retention and traffic that
  this skill cannot see. Treat `Monthly Cost Estimate` as a planning figure, never as a
  quote, and never as a provider price list.
- It does not recommend a specific provider on a current price. Provider capabilities,
  pricing and free tiers change; verify against the provider's own current documentation.
- Log volume, cardinality and ingestion cost are the usual cause of an unexpected bill, and
  they cannot be estimated here without real traffic.
- It cannot tell you what is currently running, what is currently alerting, or whether the
  current setup already covers the worst failure. That needs access.
- Uptime, latency and error-rate targets are engineering commitments. They are not
  business promises, and a target that is missed is a trigger for a decision, not a
  contractual breach.
- SLOs do not replace a backup, a restore test, or a disaster recovery plan. A monitored
  service with no tested restore is still a lost database.
- Compliance requirements around logging, retention and personal data are jurisdiction and
  sector specific, and are not modelled here.
- Security monitoring, intrusion detection and access review are out of scope; use
  `security-and-privacy`.
- It cannot judge whether a provider, region or architecture is right. It structures the
  question.


See the [Security & Safety Notes](references/security-safety-notes.md) reference for the full guidance.

