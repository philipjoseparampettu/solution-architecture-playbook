# Solution Architecture Playbook

Reusable reference workflow and Markdown templates for Solution Architecture, separated from host-specific automation repositories such as `/data/infra`.

## Repository Layout
- `README.md`
- `workflow/sa-process-guide.md`
- `templates/madr-template.md`
- `templates/sad-template.md`
- `templates/nfr-matrix-template.md`
- `templates/threat-model-template.md`
- `templates/rollout-rollback-template.md`

## Where Completed Artifacts Belong (Repo vs. SaaS vs. Multi-Repo)
- Keep this repository strictly for generic templates and process guides—do not store project-specific SADs or secrets here.
- Single-codebase implementation notes: Co-locate low-level ADRs and component READMEs with the source code.
- SaaS / COTS solutions (no source repo): Store SADs, tenant/integration specs, data-classification notes, and procurement/renewal ADRs in a dedicated architecture or domain documentation repo (or approved enterprise portal) with links to vendor tickets/RFPs.
- Multi-repo or cross-project initiatives: Host the end-to-end SAD, NFR matrix, threat model, and cross-cutting ADRs in a shared architecture repo, then link back to each service repo for implementation details.

## Quick Links
- Process Guide: [workflow/sa-process-guide.md](workflow/sa-process-guide.md)
- MADR Template: [templates/madr-template.md](templates/madr-template.md)
- SAD Template: [templates/sad-template.md](templates/sad-template.md)
- NFR Matrix Template: [templates/nfr-matrix-template.md](templates/nfr-matrix-template.md)
- Threat Model Template: [templates/threat-model-template.md](templates/threat-model-template.md)
- Rollout & Rollback Template: [templates/rollout-rollback-template.md](templates/rollout-rollback-template.md)
