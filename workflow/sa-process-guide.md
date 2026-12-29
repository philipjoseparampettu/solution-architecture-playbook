# End-to-End Solution Architecture Process Guide

## Sequence Assessment
Putting functional requirements and Non-Functional Requirements (NFRs) ahead of technology selection is the right instinct—NFRs and hard constraints shape architecture far more than feature lists or preferred tools.

### Key Gaps to Close in Real-World Practice
- Business context before system requirements: Anchor on why the initiative exists, success criteria, stakeholders, and non-goals before cataloging features.
- Constraints, assumptions & stakeholder alignment: Surface budgets, quotas, OS/MDM restrictions, licensing, and team skills early.
- Security, risk & cost review: Evaluate trust boundaries, STRIDE threats, and total cost of ownership before committing to a design.
- ADRs during design (not just at the end): Record high-impact or hard-to-reverse choices in MADR format as decisions are made so the SAD stays concise and rationale is preserved.
- Rollout & lifecycle governance after writing the doc: Pair risky changes with tested rollback steps, post-deploy verification gates, and revisit triggers.

## Progressive Disclosure: Rule of Thumb (Avoid Template Bloat)
The SAD is the summary hub; the other templates are zoom-in working artifacts. Do not duplicate full matrices or runbooks inside the SAD—keep a brief summary and link out.

- Small project, script, or internal tool: Start with an ADR (or short SAD); skip standalone matrices and rollout checklists.
- New system, platform build, or SaaS onboarding: SAD + ADRs (plus an NFR Matrix when comparing vendors or sizing capacity).
- External exposure, new auth/OAuth, or sensitive/PII data: Add a Threat Model for each trust-boundary crossing.
- Risky migration, DB change, or major upgrade: Add a Rollout & Rollback Plan before touching production.

## 10-Step Solution Architecture Lifecycle

1. Frame Business Context, Goals & Scope: Define why the solution exists, what success looks like, who the stakeholders are, and explicit non-goals (what is out of scope).
2. Identify Functional Requirements, Constraints & Assumptions: Capture what the system must do, plus hard boundaries you cannot change (budget, existing OS/cloud, quotas, licensing, compliance, team skills, MDM policies).
3. Define Non-Functional Requirements / Quality Attributes: Turn vague goals into measurable targets using `templates/nfr-matrix-template.md` (availability, RPO/RTO, latency, capacity, security, maintainability) before picking tools.
4. Map System Context, Components & Data Flows: Sketch C4 Level 1 (Context) and Level 2 (Containers), plus where data lives, moves, and is classified.
5. Evaluate Options & Select Technology Stack: Compare 2-3 viable options against your NFRs and constraints (build vs. buy vs. self-host, TCO, operational burden).
6. Record Key Decisions in ADRs: Use `templates/madr-template.md` whenever you make a high-impact or hard-to-reverse choice.
7. Design Security, Reliability & Operations: Layer in auth, network exposure, secrets management, backups/DR, monitoring, and a STRIDE pass (`templates/threat-model-template.md`) for every trust boundary.
8. Write the Solution Architecture Document (SAD): Synthesize the design into `templates/sad-template.md`, linking out to NFRs, threat model, and ADRs.
9. Architecture Review & Stakeholder Sign-Off: Walk stakeholders, security, and operations through the SAD and open questions, and formally accept residual risks.
10. Rollout, Validation & Lifecycle Governance: Prepare `templates/rollout-rollback-template.md` for risky changes, verify NFRs after deployment, and set revisit triggers.

## Documentation Freshness & Diagram Governance
- Maintain one living baseline SAD per domain/system; treat project specs as deltas and merge or archive them after release.
- Tie documentation updates to existing gates (PR checklists, ARB reviews, change tickets) with an explicit owner and review date.
- Prefer a single architecture-as-code model (e.g., Structurizr DSL with `include`/`exclude` and lifecycle tags) over per-change redraws.
- Validate DSL changes with loose, path-triggered or federated checks (syntax, required tags, non-empty views, boundary rules) rather than blocking every app repo on unrelated edits.
- For SaaS/COTS systems without code repos, enforce drift accountability through central architecture ownership, `CODEOWNERS`, and change-record links.

## Additional Conditional Checks (Use Only When Applicable)
Fold these into the SAD or Rollout/Rollback plan rather than creating extra standalone documents:
- **API, Event & Integration Contracts (Optional):** Link OpenAPI/AsyncAPI specs, versioning, idempotency, and retry/DLQ rules for cross-system or SaaS integrations.
- **Data Lifecycle & Ownership (Optional):** Define Source of Truth, PII/PHI classification, and retention/purge rules when data crosses compliance or multi-system boundaries.
- **FinOps & Cost Watchpoints (Optional):** Track ongoing cost drivers (seats, egress, storage, API/AI spend) and budget alerts for paid or metered platforms.
- **Day 2 Support Model (Optional):** Confirm Tier 1–3 ownership, alert routing, and key maintenance runbooks before go-live.
- **Decommissioning / Sunset (Optional):** Add a short sunset checklist whenever replacing or retiring a legacy system or SaaS contract.
