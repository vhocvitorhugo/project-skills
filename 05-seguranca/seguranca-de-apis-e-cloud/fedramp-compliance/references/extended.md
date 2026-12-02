# Conteúdo modularizado

  section_10: "System Environment and Special Considerations"
  section_11: "System Interconnections"
  section_12: "Laws, Regulations, Policies Applicable"
  section_13: "Minimum Security Controls"

  key_attachments:
    - "Control Implementation Summary (CIS) workbook"
    - "Network architecture diagrams"
    - "Data flow diagrams"
    - "Interconnection security agreements (ISAs)"
    - "Incident response plan"
    - "Contingency plan"
    - "Configuration management plan"
```

The family list is a subset, not a complete Rev5 baseline; in particular, resolve supply-chain (SR) controls and agency-specific privacy requirements from the official control set.

## POA&M (Plan of Action and Milestones) Tracking

```yaml
# poam_template.yaml
poam_entry:
  - id: "POAM-2025-001"
    weakness: "AC-2(3) - Automated account disable after 90 days inactivity not implemented"
    control: "AC-2"
    risk_level: "moderate"
    finding_source: "3PAO Annual Assessment - 2025"
    date_identified: "2025-03-15"
    scheduled_completion: "2025-06-15"
    milestone_1:
      description: "Configure IdP inactivity policy"
      target_date: "2025-04-15"
      status: "complete"
    milestone_2:
      description: "Test automated disable in staging"
      target_date: "2025-05-01"
      status: "in_progress"
    milestone_3:
      description: "Deploy to production and validate"
      target_date: "2025-06-15"
      status: "not_started"
    responsible_party: "IAM Team"
    status: "open"
    vendor_dependency: false

  - id: "POAM-2025-002"
    weakness: "RA-5 - Vulnerability scan coverage does not include container images"
    control: "RA-5"
    risk_level: "high"
    finding_source: "3PAO Annual Assessment - 2025"
    date_identified: "2025-03-15"
    scheduled_completion: "2025-05-15"
    milestone_1:
      description: "Evaluate and select container scanning tool"
      target_date: "2025-04-01"
      status: "complete"
    milestone_2:
      description: "Integrate scanning into CI/CD pipeline"
      target_date: "2025-04-30"
      status: "in_progress"
    milestone_3:
      description: "Demonstrate full coverage to 3PAO"
      target_date: "2025-05-15"
      status: "not_started"
    responsible_party: "Security Engineering"
    status: "open"
    vendor_dependency: false

poam_aging_thresholds:
  high: "Must be resolved within 30 days"
  moderate: "Must be resolved within 90 days"
  low: "Must be resolved within 180 days"
  overdue_escalation: "Reported to authorizing official monthly"
```

Treat the sample aging thresholds, CVSS labels and assessment cadence below as historical planning examples. Populate actual deadlines from the adopted rules and agency-approved package; do not infer a full assessment rotation or remediation approval from this sample.

## Continuous Monitoring (ConMon) Procedures

```yaml
continuous_monitoring:
  monthly:
    vulnerability_scanning:
      scope: "All operating systems, databases, web applications, and containers"
      tool: "Tenable.io, Qualys, or equivalent"
      deliverable: "Monthly scan report with remediation status"
      sla:
        critical_cvss_9_plus: "Remediate within 30 days"
        high_cvss_7_to_9: "Remediate within 30 days"
        moderate_cvss_4_to_7: "Remediate within 90 days"
        low_cvss_below_4: "Remediate within 180 days"

    poam_updates:
      action: "Update all open POA&M items with current status"
      deliverable: "Updated POA&M spreadsheet submitted to agency"
      content:
        - "Milestone completion updates"
        - "New POA&M items from scans"
        - "Closed POA&M items with evidence"

    inventory_updates:
      action: "Review and update system component inventory"
      deliverable: "Updated hardware and software inventory"

  quarterly:
    - "Review and update SSP with any system changes"
    - "Submit ConMon deliverables package to agency"
    - "Review access control lists and user accounts"
    - "Update network diagrams if changes occurred"

  annual:
    security_assessment:
      performed_by: "3PAO"
      scope: "Subset of controls (~1/3 each year, full coverage in 3 years)"
      deliverable: "Security Assessment Report (SAR)"

    penetration_testing:
      performed_by: "3PAO or qualified third party"
      scope: "External and internal network, web applications"
      deliverable: "Penetration test report with findings"

    contingency_plan_test:
      scope: "Full DR/BCP test including failover"
      deliverable: "Contingency plan test report"

    incident_response_test:
      scope: "Tabletop exercise or functional exercise"
      deliverable: "IR test report with lessons learned"
```

## Cryptographic Module Evidence

Identify the exact module certificate, version, operational environment and approved mode in CMVP. FIPS 140-2 certificates moved to historical status in September 2026; consult current transition guidance and record any residual vulnerability/risk with the responsible authority. “FIPS-compatible” or a local mode flag is not validation. The following commands only collect partial local evidence; they do not prove the application uses the validated module for every cryptographic operation. Use only endpoints you administer or are authorized to inspect.

```bash
# Verify FIPS mode is enabled on Linux systems
cat /proc/sys/crypto/fips_enabled
# A value of 1 is a local mode indicator, not a validation certificate

# Check OpenSSL FIPS module
openssl version
openssl list -providers  # Provider availability alone does not show application usage

# AWS: Use FIPS endpoints
# Example: Use FIPS endpoint for S3
aws s3 ls --endpoint-url https://s3-fips.us-east-1.amazonaws.com

# Configure AWS CLI for FIPS
# ~/.aws/config
# [default]
# use_fips_endpoint = true

# Verify TLS configuration meets FedRAMP requirements
openssl s_client -connect your-service.example.com:443 -servername your-service.example.com -verify_return_error -verify_hostname your-service.example.com -tls1_2 < /dev/null
# Must be TLS 1.2 or higher with FIPS-approved cipher suites
```

## FedRAMP Authorization Checklist

```yaml
authorization_checklist:
  pre_authorization:
    - "Determine impact level (Low, Moderate, High)"
    - "Resolve current certification path, class and agency ATO requirements"
    - "Engage FedRAMP PMO for readiness assessment"
    - "Select 3PAO from FedRAMP marketplace"
    - "Complete SSP with all control implementations documented"
    - "Develop required policies and procedures"
    - "Implement all applicable NIST 800-53 controls"
    - "Ensure currently acceptable CMVP-validated cryptographic modules in use"

  assessment:
    - "3PAO conducts readiness assessment (optional but recommended)"
    - "3PAO conducts full security assessment"
    - "3PAO delivers Security Assessment Report (SAR)"
    - "Develop POA&M for all findings"
    - "Remediate critical and high findings before authorization"

  authorization_package:
    - "System Security Plan (SSP)"
    - "Security Assessment Report (SAR)"
    - "Plan of Action and Milestones (POA&M)"
    - "Continuous Monitoring Plan"
    - "Incident Response Plan"
    - "Contingency Plan"
    - "Configuration Management Plan"
    - "Control Implementation Summary (CIS)"
    - "Interconnection Security Agreements"

  post_authorization:
    - "Establish ConMon program with monthly deliverables"
    - "Monthly vulnerability scanning and POA&M updates"
    - "Annual 3PAO assessment of control subset"
    - "Annual penetration testing"
    - "Report significant changes to authorizing official"
    - "Report incidents under the applicable current procedure and contract"
    - "Maintain authorization by meeting ConMon requirements"
```

## Worked Evidence Example

For AC-2, identify the IdP tenant and accounts inside the system boundary, name the implementation owner, and link the approved account-lifecycle procedure. Collect a dated configuration export and a staging disable/re-enable test result; record inherited versus provider-owned responsibilities separately. If the test fails, create a POA&M item with the exact gap, affected assets, owner, milestones and applicable due date. A completed spreadsheet row is evidence tracking, not a certification decision.

## Sources and Version Limits

- [2026 transition timeline](https://github.com/FedRAMP/2026/blob/main/content/timeline.md)
- [Current certification classes](https://marketplace.fedramp.gov/)
- [JAB transition](https://www.fedramp.gov/archive/2024-08-12-moving-to-one-fedramp-authorization-an-update-on-the-jab-transition/)
- [FIPS transition guidance](https://help.fedramp.gov/hc/en-us/articles/53386638354843-Q-Will-FedRAMP-provide-guidance-on-the-sunsetting-of-FIPS-140-2-What-do-I-do-if-our-planned-140-3-Module-is-not-yet-approved)
- [Incident procedure update and contract caveats](https://www.fedramp.gov/notices/0012/)

## Best Practices

- Start with a FedRAMP Readiness Assessment to identify gaps before the formal 3PAO assessment
- Use the FedRAMP SSP template exactly as provided to avoid review delays
- Inherit controls from your IaaS provider (AWS GovCloud, Azure Government) and document the inheritance clearly
- Implement currently acceptable CMVP-validated cryptographic modules for all encryption (TLS, at-rest, key management)
- Automate continuous monitoring deliverables to reduce manual effort and human error
- Maintain POA&M items within aging thresholds; overdue items risk losing authorization
- Report significant system changes to the authorizing official before implementation
- Treat the SSP as a living document and update it with every change to the system boundary
- Resolve current incident recipients and deadlines from the adopted rules and contracts; do not assume one universal one-hour CISA rule
- Engage the FedRAMP PMO early and often for guidance on the authorization process

## Limitations

- Guidance and checklists only; not legal advice and not a substitute for a qualified auditor.
- Docs-only import: upstream templates and scripts not bundled.

### Example

```markdown
Map this skill's control checklist to our current evidence and list gaps.
```

> Adapted from [BagelHole/DevOps-Security-Agent-Skills](https://github.com/BagelHole/DevOps-Security-Agent-Skills) (MIT); frontmatter, When to Use/Limitations, and safety boundaries added for upstream compliance. Docs-only import: helper scripts and templates not bundled.
