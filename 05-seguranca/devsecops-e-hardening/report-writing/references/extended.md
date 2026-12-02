# Conteúdo modularizado


---

## IMMUNEFI REPORT TEMPLATE

```markdown
# [Bug Class] — [Protocol Name] — [Severity]

## Summary

[One paragraph with: root cause, affected function, economic impact, attack cost.
Include numbers where possible: "attacker can drain $X in Y transactions."]

## Vulnerability Details

**Contract:** `VulnerableContract.sol`
**Function:** `claimRedemption()`
**Bug Class:** Accounting State Desynchronization
**Severity:** Critical

### Root Cause

[Exact code snippet showing the vulnerable code with comments]

## Proof of Concept

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;
// Foundry PoC — run: forge test --match-test test_exploit -vvvv

contract ExploitTest is Test {
    // ... full working exploit
}
```

## Impact

[Quantified: "Attacker can drain X% of TVL = $Y at current rates.
Requires $Z gas. Attack is repeatable."]

## Recommended Fix

[Specific code change with before/after]
```

---

## CVSS 3.1 QUICK SCORING

### Formula
```
CVSS = f(AV, AC, PR, UI, S, C, I, A)
```

### Calculate from the actual scenario

Use the official FIRST calculator for the version required by the program. CVSS metrics are not additive points, and a vulnerability class has no fixed score. Record the complete vector and evidence for each metric, including the correct privilege weight under the chosen Scope in v3.1. Program priority/bounty categories are separate from CVSS.

---

## SEVERITY DECISION GUIDE

### Critical (P1)
- Full account takeover of any user without interaction
- Remote code execution
- SQLi with ability to dump/modify entire DB
- Auth bypass to admin panel
- SSRF to cloud metadata → IAM credentials exfil

### High (P2)
- Mass PII exposure (email, phone, SSN, payment data)
- Privilege escalation from user to admin
- SSRF reaching internal services (data returned)
- Stored XSS executing for all users of sensitive feature
- Payment bypass / financial loss without limit

### Medium (P3)
- IDOR on specific user's non-critical data
- XSS on low-sensitivity page requiring victim interaction
- CSRF on important but non-critical action
- Rate limit bypass on OTP (with effort demonstrated)

### Low (P4)
- Information disclosure (non-sensitive, no PII)
- Clickjacking on sensitive action WITH working PoC
- CORS on limited data

---

## SEVERITY SELF-ASSESSMENT

These are evidence questions, not an additive severity formula:
```
1. Exposes PII / health / financial data of other users?        → assess the applicable confidentiality/integrity/availability impact
2. Allows account takeover or privilege escalation?             → assess the demonstrated privilege/impact boundary
3. Requires ZERO user interaction from victim?                  → assess the applicable confidentiality/integrity/availability impact
4. Affects ALL users (not specific condition)?                  → assess the applicable confidentiality/integrity/availability impact
5. Remotely exploitable with no internal network access?        → choose the correct vector metric, without a preset severity
```

---

## DOWNGRADE COUNTERS

| Program Says | Counter With |
|---|---|
| "Requires authentication" | "Attacker needs only a free account — no special role or permission" |
| "Limited impact" | "Affects [N] users / exposes [PII type] / $[amount] at risk" |
| "Already known" | "Show me the report number — I searched hacktivity and found none" |
| "By design" | "Show me the documentation stating this is intended behavior" |
| "Low CVSS" | "CVSS doesn't capture business impact — attacker can extract [X] in [Y] minutes" |
| "Not exploitable" | "Here is the exact response showing victim's data returned to attacker session" |

---

## THE 60-SECOND PRE-SUBMIT CHECKLIST

```
[ ] Title follows formula: [Class] in [endpoint] allows [actor] to [impact]
[ ] First sentence states exact impact in plain English
[ ] Steps to Reproduce has exact HTTP request (copy-paste ready)
[ ] Response showing the bug is included (screenshot or JSON body)
[ ] Two test accounts used — not just one account testing itself
[ ] CVSS score calculated and included
[ ] Recommended fix is 1-2 sentences (not a lecture)
[ ] No typos in endpoint paths or parameter names
[ ] Report is < 600 words — triagers skim long reports
[ ] Severity claimed matches impact described — don't overclaim
[ ] Observed facts and untested hypotheses are clearly separated
[ ] PoC is reproducible by triager from a fresh state
```

---


## Contents

- [CVSS 4.0 QUICK REFERENCE (newer programs)](references/details.md)
- [HUMAN TONE GUIDELINES](references/details.md)
- [STEPS TO REPRODUCE FORMAT (triager-optimized)](references/details.md)
- [Related Skills & Chains](references/details.md)
- [Operator Notes (Claude-BugHunter)](references/details.md)

## When to Use

- You need this skill's process guidance (reporting format, evidence handling, detection notes, or scope triage) during an authorized engagement.
- No active probing is involved in this step.

## Limitations

- Process guidance only; it does not authorize probing or exploitation — those steps need their own authorized skill and confirmation gate.
- Docs-only import: upstream templates, commands, and research assets are not bundled.

### Example

```markdown
Apply this skill's checklist to the current engagement notes and report gaps.
```

> Adapted from [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) (MIT); frontmatter, When to Use/Limitations, and safety boundaries added for upstream compliance. Docs-only import: executable helpers, commands, engine, and research assets not bundled.

## Evidence, disclosure and template limits

All accounts, counts, financial values, scenarios and reported impacts in templates are illustrative placeholders, not verified findings or evidence of a real engagement. Two test accounts support a cross-account proof, not a claim that all users or 100K records are affected. Do not enumerate or exfiltrate additional records to quantify impact; use owner-provided scope and a minimal approved proof. Mark unknown reach, causality, exploitability and policy explicitly rather than replacing uncertainty with confident language. Report suspected security issues through the authorized disclosure channel even if further proof would be unsafe or prohibited; missing optional sibling skills must not block responsible reporting. Sanitize secrets/PII, retain necessary reproducibility privately, and obtain explicit authorization before submitting a report, replying to triagers or uploading screenshots/videos to external services. A duplicate need not have a publicly visible report; request clarification respectfully without asserting nondisclosure proves novelty. CVSS/VRT/platform templates and word limits are examples requiring current program confirmation, not universal law or payout guarantees.
