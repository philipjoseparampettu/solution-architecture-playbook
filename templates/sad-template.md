# Solution Architecture Document (SAD): {System / Project Name}

> **When to use:** Starting a new system, major architecture overhaul, or formal architecture review.
> **Why:** Single end-to-end blueprint aligning business goals, NFRs, components, data, security, and operations.
> **How:** Copy to `docs/sad-{system}.md`, update status as it progresses from Draft to Approved, and link related ADRs.

| Metadata | Details |
| :--- | :--- |
| **Document Owner** | {Name / Solution Architect} |
| **Version** | 1.0 |
| **Status** | {Draft / In Review / Approved} |
| **Last Updated** | YYYY-MM-DD |
| **Repository / Links** | {Git URL, Issue Tracker, Runbook Links} |

## 1. Executive Summary
{2–4 sentences explaining what this solution does, the business/technical problem it solves, and the high-level architectural approach.}

## 2. Business Goals, Scope & Non-Goals
### In Scope
- {Deliverable or capability 1}
- {Deliverable or capability 2}

### Out of Scope (Non-Goals)
- {Explicitly excluded capability 1}
- {Explicitly excluded capability 2}

### Key Constraints & Assumptions
- **Constraints:** {Hardware limits, budget, cloud quotas, OS requirements, compliance}
- **Assumptions:** {Dependencies assumed true for this design}

## 3. Stakeholders & Quality Attributes (NFRs)
| Attribute | Target / Requirement | Measurement / Verification |
| :--- | :--- | :--- |
| **Availability / Uptime** | {e.g., 99.5% local LAN} | {Monitoring / check} |
| **RPO (Recovery Point Objective)** | {e.g., 24 hours} | {Backup schedule} |
| **RTO (Recovery Time Objective)** | {e.g., 2 hours} | {DR restore test} |
| **Performance / Capacity** | {e.g., < 15 GiB cloud footprint} | {Quota check} |
| **Security / Privacy** | {e.g., Zero secrets in cloud backups} | {Exclusion filter audit} |

## 4. Architecture Overview (C4 Level 1 & 2)
### System Context
- **Users / Actors:** {Who interacts with the system}
- **External Systems:** {Cloud APIs, OAuth providers, third-party integrations}

### Container / Component Breakdown
| Component | Technology | Host / Location | Responsibility |
| :--- | :--- | :--- | :--- |
| {e.g., Media Server} | {Docker / Immich} | {Pop!_OS 192.168.2.17} | {Stores & serves photos} |
| {e.g., Offsite Backup} | {rclone + cron} | {Google Drive} | {Filtered rolling backup} |

## 5. Data Architecture & Flows
- **Primary Data Stores:** {Databases, persistent volumes, file mounts}
- **Data Classification:** {Public / Internal / Confidential / Secrets}
- **Retention & Archival Policy:** {Hot vs. cold storage, rolling windows, deletion rules}
- **Backup & Replication Flow:** {Source -> Filter -> Destination -> Frequency}

## 6. Security, Access Control & Networking
- **Authentication & Authorization:** {OAuth, API keys, SSO, RBAC}
- **Network Exposure:** {LAN-only, VPN / Tailscale, reverse proxy, firewall rules}
- **Secrets Management:** {Where `.env` / tokens live; explicit exclusions from Git and cloud sync}
- **Encryption:** {In transit (TLS/WireGuard) and at rest}

## 7. Deployment, Operations & Monitoring
- **Deployment Method:** {Docker Compose, systemd, CI/CD}
- **Automation / Scheduling:** {Cron jobs, timers, concurrency locking e.g. `flock`}
- **Logging & Alerting:** {Log paths, rotation, failure notification strategy}
- **Disaster Recovery:** {Link to `runbook-dr.md`, restore order, dry-run procedure}

## 8. Architectural Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| {e.g., Cloud quota exhaustion} | {Medium} | {High} | {Dynamic rolling-year filter + quota guard} |
| {e.g., Single disk failure} | {Low} | {Critical} | {3-2-1 backup with offline HDD} |

## 9. Related Architectural Decision Records (ADRs)
- [ADR-0001: {Title}](../adr/0001-example.md)

## 10. Open Questions
- [ ] {Question 1 — Owner / Target Date}
- [ ] {Question 2 — Owner / Target Date}

## Data Architecture & Integration Contracts (Optional - Include for Multi-System or PII/SaaS Designs)
- **Source of Truth (SoT):** Which system is authoritative for each core entity/record?
- **Data Classification & PII/PHI:** Public / Internal / Confidential / Restricted
- **Retention, Archival & Purge:** Retention window, legal holds, and deletion triggers
- **Interface Contracts:** Link to OpenAPI/AsyncAPI specs, webhook schemas, versioning policy, idempotency, rate limits, and retry/DLQ behavior

## FinOps & Day 2 Operational Readiness (Optional - Include for Production / Paid Platforms)
- **Ongoing Cost Drivers:** Per-seat licensing growth, storage/egress curves, or API/AI token spend
- **Cost Guardrails:** Budget alerts, scaling caps, or quota thresholds
- **Support Model & Ownership:** Tier 1–3 / on-call owner, SLOs, and what alerts actually page a human
- **Key Day 2 Runbooks:** Certificate rotation, secret expiry, failover, and vendor-outage fallback
