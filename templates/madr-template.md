---
status: "{proposed | accepted | rejected | deprecated | superseded by ADR-XXXX}"
date: YYYY-MM-DD
decision-makers: ["{Name / Role}"]
consulted: ["{Name / Team}"]
informed: ["{Name / Team}"]
tags: ["{security | storage | network | data | cloud}"]
---

# ADR-XXXX: {Short, Noun-Phrase Title of Decision}

> **When to use:** Any significant technical, security, storage, or tooling decision with long-term impact or meaningful tradeoffs.
> **Why:** Captures *why* a choice was made so future audits and upgrades don't repeat past mistakes.
> **How:** Copy to `docs/adr/XXXX-slug.md`, fill all sections, keep old ADRs immutable (supersede rather than delete).
>
> **Lifecycle:**
> - **Options Analysis:** Context + Options + Score + Recommendation *(exploratory & editable)*
> - **ADR (`Proposed`):** Draft & editable *(links or summarizes Options Analysis + takes a stand on the recommendation, awaiting yes/no approval)*
> - **ADR (`Accepted`):** Finalized & immutable *(committed decision + options analyzed + accepted consequences; never overwritten—only `Superseded` later by a new ADR)*

## Context and Problem Statement
{Describe the technical or business context, constraints, and the specific problem that needs a decision. Include measurable drivers such as budget, quota limits, latency, compliance, or operational overhead.}

## Decision Drivers
- {Driver 1 — e.g., Stay under 15 GiB offsite cloud storage quota}
- {Driver 2 — e.g., Minimize ongoing maintenance and manual intervention}
- {Driver 3 — e.g., Prevent accidental secret exposure or destructive overwrites}

## Considered Options
1. **{Option 1 — Chosen / Candidate}**
2. **{Option 2 — Alternative}**
3. **{Option 3 — Do Nothing / Status Quo}**

## Decision Outcome
**Chosen option:** "{Option 1}", because {concise justification linking directly back to the Decision Drivers}.

### Consequences
- **Good:** {Positive technical, cost, security, or operational outcome}
- **Bad:** {Known tradeoff, limitation, or debt introduced}
- **Neutral:** {Side effects that are neither strictly positive nor negative}

### Confirmation & Verification
{How will we verify that the decision is implemented correctly and continues to hold? E.g., automated tests, cron health checks, dry-run restore tests, quarterly audit.}

## Pros and Cons of the Options

### {Option 1}
- **Good:** {Argument a}
- **Good:** {Argument b}
- **Bad:** {Argument c}

### {Option 2}
- **Good:** {Argument a}
- **Bad:** {Argument b}

### {Option 3 — Do Nothing}
- **Good:** Zero implementation effort
- **Bad:** {Risk or failure mode left unaddressed}

## More Information
- **Options Analysis:** {Link to full Options Analysis doc, or "Inline above" for smaller decisions}
- **Related ADRs:** {Links to ADR-YYYY}
- **References:** {Links to runbooks, vendor docs, RFCs, or benchmarks}
- **Revisit Trigger:** {Condition under which this decision should be re-evaluated, e.g., data exceeds X GB or team grows beyond Y users}
