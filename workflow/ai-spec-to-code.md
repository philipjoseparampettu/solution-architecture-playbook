# AI Spec-to-Code Execution Workflow

## Purpose
A repeatable implementation workflow used **after** architecture approval (extending **Step 10** of `workflow/sa-process-guide.md`) when building or modifying systems with AI coding assistants (such as Gemini CLI or Aider).

**Important:** This is an **execution guide**, not a project deliverable template to submit. It ensures AI-assisted coding stays anchored to your approved SAD, ADRs, and NFRs instead of drifting into ad-hoc changes.

## Prerequisites
- Approved **SAD** or short **ADR** defining the boundary, stack, and key NFRs
- Clear **non-goals** (what the AI must *not* modify)
- Local test runner or verification command ready (unit tests, linter, build, or Playwright)

## 6-Step Execution Loop

1. **Anchor Context (Spec First)**
   Feed the AI only the relevant slice: the specific ADR/SAD section, target files, and hard constraints (language version, no new paid dependencies, error-handling conventions). Avoid dumping the entire repository.
2. **Decompose into Vertical Slices**
   Break the work into small, independently verifiable increments (e.g., 1 endpoint, 1 UI flow, 1 script change) rather than asking for an entire feature in one prompt.
3. **State Explicit Guardrails in the Prompt**
   Specify:
   - What must *not* change (schemas, existing API contracts, unrelated files)
   - Required edge cases and failure behavior
   - Verification criteria (what proves it works)
4. **Generate & Run Automated Verification**
   Have the AI write or update tests alongside the code, then run build, lint, and test checks locally (unit/integration or end-to-end tests like Playwright). Never trust generated code without executing checks.
5. **Human Diff & Architecture Review**
   Inspect `git diff` specifically for:
   - Hidden dependencies or scope creep
   - Security / auth / secret-handling issues
   - Alignment with the ADR and NFR targets (latency, memory, simplicity)
6. **Drift Check & Commit**
   If implementation uncovered a new constraint or forced a design change, update the **ADR** or **living baseline SAD** before merging—or log a follow-up ticket—so docs and code stay aligned.
