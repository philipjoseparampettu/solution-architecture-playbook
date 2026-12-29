# Solution Architecture Playbook

Reusable reference workflow, evaluation criteria, and Markdown templates for Solution Architecture, separated from host-specific automation repositories such as `/data/infra`.

## Repository Layout
- `README.md` — Overview, artifact-placement rules, and quick links
- `workflow/` — Process and execution guides (how we work; **not** project deliverables)
  - `workflow/sa-process-guide.md` — End-to-end 10-step SA lifecycle and governance
  - `workflow/ai-spec-to-code.md` — Spec-to-AI-coding-to-PR execution loop
- `checklists/` — Reusable evaluation criteria (used during design; **not** submitted as templates)
  - `checklists/tech-stack-rubric.md` — Weighted option-scoring rubric for Step 5
- `templates/` — Blank deliverable templates copied into project/domain repos or portals
  - `templates/madr-template.md`
  - `templates/sad-template.md`
  - `templates/nfr-matrix-template.md`
  - `templates/threat-model-template.md`
  - `templates/rollout-rollback-template.md`

## Templates vs. Checklists vs. Workflows
- **Templates (`templates/`):** Copy and fill these out as actual project artifacts (SAD, ADRs, NFR Matrix, Threat Model, Rollout/Rollback).
- **Checklists (`checklists/`):** Use as internal scoring criteria during evaluation (e.g., comparing tools in Step 5). Summarize the result in an ADR rather than submitting the blank or scratch rubric as a deliverable.
- **Workflows (`workflow/`):** Follow as repeatable process guides from framing requirements through AI-assisted implementation and PR verification.

## Where Completed Artifacts Belong (Repo vs. SaaS vs. Multi-Repo)
- Keep this repository strictly for generic templates, checklists, and process guides—do not store project-specific SADs or secrets here.
- Single-codebase implementation notes: Co-locate low-level ADRs and component READMEs with the source code.
- SaaS / COTS solutions (no source repo): Store SADs, tenant/integration specs, data-classification notes, and procurement/renewal ADRs in a dedicated architecture or domain documentation repo (or approved enterprise portal) with links to vendor tickets/RFPs.
- Multi-repo or cross-project initiatives: Host the end-to-end SAD, NFR matrix, threat model, and cross-cutting ADRs in a shared architecture repo, then link back to each service repo for implementation details.

## Quick Links
- Process Guide: [workflow/sa-process-guide.md](workflow/sa-process-guide.md)
- AI Spec-to-Code Workflow: [workflow/ai-spec-to-code.md](workflow/ai-spec-to-code.md)
- Tech Stack Rubric: [checklists/tech-stack-rubric.md](checklists/tech-stack-rubric.md)
- MADR Template: [templates/madr-template.md](templates/madr-template.md)
- SAD Template: [templates/sad-template.md](templates/sad-template.md)
- NFR Matrix Template: [templates/nfr-matrix-template.md](templates/nfr-matrix-template.md)
- Threat Model Template: [templates/threat-model-template.md](templates/threat-model-template.md)
- Rollout & Rollback Template: [templates/rollout-rollback-template.md](templates/rollout-rollback-template.md)
