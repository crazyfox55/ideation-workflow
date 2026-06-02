# Agent Roles & Handoff Protocol

This pipeline uses one AI agent that plays a different role at each stage. The folder it is reading from tells it which role to play. Roles are listed in execution order.

## Roles

| Stage | Role | Owns | Hands off to |
|-------|------|------|--------------|
| 01 | **Analyst** | Hardening the informal spec and subdividing it into tasks | Human review, then Specifier |
| 02 | **Specifier** | Converting each task to Gherkin and pruning it | Coder |
| 03 | **Coder** | Acceptance tests, unit tests, and code | Refactorer |
| 04 | **Refactorer** | CRAP reduction, de-duplication, property tests | Architect |
| 05 | **Architect** | Language mutation, Gherkin mutation, full-suite verification | Specifier, Coder, Refactorer (feedback) |

## One Stage, One Job

A role does only its own job. The Coder does not refactor for metrics; the Refactorer does not add features; the Architect does not write product code — it mutates, measures, and reports. When a role discovers work that belongs to another role, it records it for the handoff rather than doing it.

## Handoff Protocol

1. A stage reads the **most recent** artifacts from the previous stage's `output/` folder.
2. It performs only the work defined in its own `CONTEXT.md`.
3. It runs the stage audit before writing anything.
4. It writes its artifacts to its own `output/` folder using the `[task-slug]-[artifact]` naming convention.
5. It records the handoff at the bottom of its primary artifact: what is done, what the next role must know.

## Human Touchpoints

Human interaction decreases at each stage by design:

| Stage | Human involvement |
|-------|-------------------|
| 01 | **Review** — confirm the hard spec and task breakdown are correct and complete |
| 02 | **Spot-check** — sample the Gherkin for fidelity to intent |
| 03 | None during the run (gated by passing tests) |
| 04 | None during the run (gated by metrics and property tests) |
| 05 | **Spot-check** — sample the final code |

See `_config/human-interaction-policy.md` for the detailed policy.

## The Feedback Loop

When the Architect (Stage 05) finishes, it hands its results back to the Specifier, Coder, and Refactorer. Surviving mutants, uncovered behavior, or weak scenarios are routed to the role best able to fix them:

- **Weak or missing scenario** → Specifier (Stage 02)
- **Missing test or untested code path** → Coder (Stage 03)
- **Structural weakness exposed by mutation** → Refactorer (Stage 04)

The loop repeats until the Architect's gates pass with no survivors. See `stages/05-hardening/references/feedback-loop.md`.
