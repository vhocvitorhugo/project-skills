# Conteúdo modularizado

      implementation: "AWS security baseline, CSP shared responsibility documented"

    "A.5.29":
      control: "Information security during disruption"
      applicable: true
      justification: "Business continuity requirement"
      implementation: "BCP/DR plans tested annually, multi-AZ deployment"

    "A.5.30":
      control: "ICT readiness for business continuity"
      applicable: true
      justification: "Ensure technology supports continuity"
      implementation: "DR runbooks, RTO/RPO defined, failover tested quarterly"

  people_controls_6:
    "A.6.1":
      control: "Screening"
      applicable: true
      implementation: "Risk-based screening consistent with applicable law, role sensitivity and privacy requirements"

    "A.6.3":
      control: "Information security awareness, education and training"
      applicable: true
      implementation: "Annual security training, phishing simulations quarterly"

    "A.6.5":
      control: "Responsibilities after termination or change of employment"
      applicable: true
      implementation: "Offboarding at the risk-appropriate termination/change time; revoke promptly under the approved procedure"

  physical_controls_7:
    "A.7.1":
      control: "Physical security perimeters"
      applicable: true  # Illustrative; assess actual offices, remote locations and provider interfaces
      implementation: "Document provider responsibilities and the organization’s own physical perimeter controls; do not exclude solely because hosting is outsourced"

  technology_controls_8:
    "A.8.1":
      control: "User endpoint devices"
      applicable: true
      implementation: "MDM enrollment, disk encryption, screen lock policy"

    "A.8.5":
      control: "Secure authentication"
      applicable: true
      implementation: "MFA required for all systems, SSO via Okta"

    "A.8.8":
      control: "Management of technical vulnerabilities"
      applicable: true
      implementation: "Weekly vulnerability scans, 30-day patch SLA for critical"

    "A.8.9":
      control: "Configuration management"
      applicable: true
      implementation: "Infrastructure as code, AWS Config rules, baseline hardening"

    "A.8.15":
      control: "Logging"
      applicable: true
      implementation: "Centralized logging via CloudWatch + SIEM, 12-month retention"

    "A.8.16":
      control: "Monitoring activities"
      applicable: true
      implementation: "SIEM alerting, 24/7 on-call rotation, anomaly detection"

    "A.8.24":
      control: "Use of cryptography"
      applicable: true
      implementation: "TLS 1.2+, AES-256 at rest, KMS key management"

    "A.8.25":
      control: "Secure development lifecycle"
      applicable: true
      implementation: "SAST/DAST in CI, code review required, dependency scanning"

    "A.8.28":
      control: "Secure coding"
      applicable: true
      implementation: "OWASP guidelines, security code review, automated linting"
```

For a complete SoA, record each necessary control, inclusion rationale, implementation status/evidence/owner, and justification for exclusions from Annex A. Do not exclude clauses 4–10 requirements or treat every Annex A control as automatically mandatory. Link each control to assessed risks, obligations and interfaces; provider certifications are assurance inputs, not inherited certification of this organization.

## Internal Audit Program

```yaml
internal_audit:
  schedule:
    frequency: "Annual full cycle, quarterly focused audits"
    cycle: "All ISMS clauses and applicable Annex A controls audited over 12 months"

  audit_plan_template:
    audit_id: "IA-2025-Q1"
    scope: "Clauses 4-10, Annex A controls A.5.1-A.5.15"
    auditor: "Internal auditor (independent of audited area)"
    audit_dates: "2025-03-10 to 2025-03-14"
    areas:
      - area: "Access Control (A.5.15)"
        auditee: "IT Security Team"
        evidence_requested:
          - "Access review records from last quarter"
          - "Joiner/mover/leaver process records"
          - "Privileged access management logs"
      - area: "Risk Management (Clause 6.1)"
        auditee: "Risk Management Team"
        evidence_requested:
          - "Current risk register"
          - "Risk assessment methodology document"
          - "Management risk review meeting minutes"

  finding_categories:
    major_nonconformity: "Requirement not met, significant risk to ISMS effectiveness"
    minor_nonconformity: "Requirement partially met, limited risk"
    observation: "Area for improvement, no requirement breach"
    positive_finding: "Notably effective implementation"

  corrective_action:
    major: "Root cause analysis within 10 days, corrective action within 30 days"
    minor: "Corrective action within 60 days"
    observation: "Address in next ISMS review cycle"
    verification: "Auditor verifies corrective action effectiveness"
```

## Management Review Meeting

```yaml
management_review:
  frequency: "At least annually, recommended quarterly"
  attendees:
    required:
      - "CEO or Managing Director"
      - "CISO or Information Security Manager"
      - "Department heads"
    optional:
      - "Internal auditor"
      - "Risk manager"
      - "External consultant"

  mandatory_inputs:
    - "Status of actions from previous management reviews"
    - "Changes in external and internal issues relevant to the ISMS"
    - "Information security performance (metrics and KPIs)"
    - "Audit results (internal and external)"
    - "Incident trends and nonconformities"
    - "Risk assessment results and risk treatment plan status"
    - "Interested party feedback"
    - "Opportunities for continual improvement"

  mandatory_outputs:
    - "Decisions on continual improvement opportunities"
    - "Decisions on changes needed to the ISMS"
    - "Resource allocation decisions"
    - "Updated risk acceptance decisions"

  kpis_to_report:
    - "Number and severity of security incidents"
    - "Vulnerability remediation SLA compliance"
    - "Security awareness training completion rate"
    - "Access review completion rate"
    - "Audit finding closure rate"
    - "Risk treatment plan progress"
    - "Patch compliance percentage"
```

## ISO 27001 Certification Checklist

```yaml
certification_checklist:
  stage_1_audit_preparation:
    - "ISMS scope documented and approved"
    - "Information security policy published"
    - "Risk assessment methodology defined"
    - "Risk assessment completed with risk register"
    - "Risk treatment plan developed"
    - "Statement of Applicability completed"
    - "ISMS objectives defined with measurable targets"
    - "Internal audit program established"
    - "At least one full internal audit completed"
    - "Management review conducted with minutes documented"
    - "Document control process in place"

  stage_2_audit_preparation:
    - "Necessary controls selected, justified and implemented as documented in the SoA"
    - "Evidence of control operation for the duration agreed with the certification body"
    - "Corrective actions from internal audit tracked and closed"
    - "Security awareness training delivered and recorded"
    - "Incident management process operational with records"
    - "Supplier security assessments performed"
    - "Business continuity plan tested"
    - "All mandatory documented information available"
    - "Employees aware of security policy and their responsibilities"

  surveillance_audit_readiness:
    - "All corrective actions from certification audit closed"
    - "Continuous internal audit schedule maintained"
    - "Management reviews conducted per schedule"
    - "Risk register updated with new threats and changes"
    - "Metrics demonstrate ISMS effectiveness"
    - "Changes to ISMS scope documented"
```

## Best Practices

- Secure visible management commitment with a signed information security policy
- Define ISMS scope carefully; too broad makes certification expensive, too narrow reduces value
- Use an asset-based risk assessment approach to ensure comprehensive coverage
- Maintain the Statement of Applicability as a living document aligned with the risk register
- Conduct internal audits with auditors independent of the area being audited
- Hold management review meetings quarterly rather than only annually
- Integrate ISO 27001 controls into daily operations rather than treating them as a separate compliance exercise
- Use metrics and KPIs to demonstrate ISMS effectiveness to auditors and management
- Plan for the 3-year certification cycle: certification audit, then two surveillance audits
- Agree evidence sufficiency and readiness with the certification body; do not promise a fixed three-month shortcut

## Limitations

- Guidance and checklists only; not legal advice and not a substitute for a qualified auditor.
- Docs-only import: upstream templates and scripts not bundled.

## Worked Evidence Example

For a cloud-hosted service, record the provider’s physical-control assurance and its scope/date, then separately assess office access, staff devices and supplier interfaces. Link findings to a risk owner and treatment decision. In the SoA, justify applicability and status using actual evidence; leave implementation unverified until tested. This does not establish certification.

### Example

```markdown
Map this skill's control checklist to our current evidence and list gaps.
```

> Adapted from [BagelHole/DevOps-Security-Agent-Skills](https://github.com/BagelHole/DevOps-Security-Agent-Skills) (MIT); frontmatter, When to Use/Limitations, and safety boundaries added for upstream compliance. Docs-only import: helper scripts and templates not bundled.
