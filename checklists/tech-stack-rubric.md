# Tech Stack Evaluation Rubric

## Purpose
A repeatable scoring criteria checklist used during **Step 5 (Evaluate Options & Select Technology Stack)** of `workflow/sa-process-guide.md`.

**Important:** This is an **internal evaluation tool**, not a project deliverable template to submit. Use it to score 2–3 viable options objectively against your NFR Matrix and hard constraints, then summarize the winning choice and trade-offs inside an **ADR (`templates/madr-template.md`)**.

## Automatic Disqualifiers (Pass / Fail)
Before scoring, eliminate any option that fails a hard constraint:
- [ ] Violates data residency, compliance, or security classification rules
- [ ] Exceeds approved budget or forces unapproved recurring subscriptions
- [ ] Incompatible with required OS, MDM, identity/SSO, or network boundaries
- [ ] Lacks a viable backup, export, or exit path (unacceptable lock-in)

## Weighted Scoring Criteria (1 = Poor, 3 = Adequate, 5 = Strong)

| Criterion | Weight | Option A | Option B | Option C | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **NFR Fit** (performance, RPO/RTO, scale) | 25% | | | | Link to NFR Matrix IDs |
| **Security & Exposure** (auth, blast radius, patching) | 20% | | | | Zero-trust / least privilege |
| **Total Cost of Ownership** (licensing, infra, maintenance) | 20% | | | | 3-year view |
| **Operational Burden** (upgrades, monitoring, debugging) | 15% | | | | Solo/small-team friendly? |
| **Team Skills & Ecosystem** (docs, community, learning curve) | 10% | | | | Existing expertise |
| **Exit Cost / Portability** (open standards, data export) | 10% | | | | Migration effort |
| **Weighted Total** | **100%** | | | | |

## Scoring Rule
1. Score each surviving option from 1 to 5 per row.
2. Multiply each score by the row weight (e.g., `4 * 0.25 = 1.00`).
3. Sum the weighted scores. If two options are within **0.25 points**, prefer the lower-complexity / lower-lock-in option.
4. Record the final decision and rejected alternatives in an ADR—do not commit filled-out rubrics into the playbook repo.
