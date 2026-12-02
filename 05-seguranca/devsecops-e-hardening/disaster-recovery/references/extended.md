# Conteúdo modularizado

            "DNSName": "primary-alb.us-east-1.elb.amazonaws.com",
            "EvaluateTargetHealth": true
          },
          "HealthCheckId": "health-check-id-primary"
        }
      },
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "api.example.com",
          "Type": "A",
          "SetIdentifier": "secondary",
          "Failover": "SECONDARY",
          "AliasTarget": {
            "HostedZoneId": "Z5678SECONDARY",
            "DNSName": "dr-alb.us-west-2.elb.amazonaws.com",
            "EvaluateTargetHealth": true
          }
        }
      }
    ]
  }'
```

## Failover runbook and worked drill

The former executable script promoted a replica and declared success after a
health URL without fencing the primary, updating app DB credentials or verifying
routing/data. Do not automate that sequence unchanged. Use an owner-approved,
service-specific runbook with explicit incident authority and rollback limits:

1. Record disruption/declaration times, intended account/regions and last verified
   recoverable transaction/replication lag. Obtain the loss acceptance decision.
2. Fence the old writer and producers, including jobs/webhooks, and verify fencing;
   a network partition can leave a healthy writer reachable from some clients.
3. Promote the selected replica with service-specific prerequisites; record the
   returned status and wait under bounded operator supervision. A promotion breaks
   the old replication relationship and may not be automatically reversible.
4. Update DR app database endpoint/secret references, migration compatibility,
   queues, session stores and allowlists. Scale approved capacity; verify readiness
   and a synthetic write/read transaction against the intended new writer.
5. Change the approved traffic records only after readiness. Primary health checks
   must identify the primary independently, not follow the failover service name.
   DNS resolution alone is not proof traffic reached DR; inspect region markers,
   TLS/SNI, caches, errors, replication consistency and external dependencies.
6. Mark restoration only after end-to-end checks pass. Notifications require an
   authorized recipient/channel and redact secrets. Report unknowns, not an
   unconditional “Operational” result. Keep the old writer fenced.
7. Fail back only after explicit resynchronization/consistency and write-fencing
   review; never bring both independent databases online as writers.

Worked tabletop: disruption 10:00 UTC, declared 10:04, DR write/read verified
10:18, latest recovered committed transaction 09:58. Measured recovery elapsed
from disruption is 18 minutes and data-age gap is 2 minutes; the 14 minutes from
declaration is a separate interval. These invented times illustrate measurement,
not a successful drill or proof of the example tier targets.

## Contents

- [DR Testing Procedures](references/details.md)
- [Terraform DR Infrastructure](references/details.md)
- [DR Compliance Checklist](references/details.md)
- [Best Practices](references/details.md)

## When to Use

- Defining RTO and RPO targets for critical systems
- Designing multi-region or multi-cloud disaster recovery architectures
- Implementing automated failover and failback procedures
- Conducting DR tests (tabletop, component, full failover)
- Meeting compliance requirements for contingency planning (SOC 2, HIPAA, FedRAMP, ISO 27001)

## Limitations

- Guidance and checklists only; not legal advice and not a substitute for a qualified auditor.
- Docs-only import: upstream templates and scripts not bundled.

### Example

```markdown
Map this skill's control checklist to our current evidence and list gaps.
```

> Adapted from [BagelHole/DevOps-Security-Agent-Skills](https://github.com/BagelHole/DevOps-Security-Agent-Skills) (MIT); frontmatter, When to Use/Limitations, and safety boundaries added for upstream compliance. Docs-only import: helper scripts and templates not bundled.
