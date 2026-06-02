# Stage 01 — Intake & Hardening

Take an informal, hand-written specification and convert it into a hard specification subdivided into discrete, reviewable tasks. This is the most human-involved stage: the analyst proposes, the human reviews and approves before anything proceeds.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| User | (conversation) | Informal handwritten spec | Starting material |
| Reference | `references/spec-format.md` | Full file | Target format for the hard spec |
| Reference | `references/task-decomposition.md` | Full file | How to subdivide into tasks |
| Policy | `../../_config/human-interaction-policy.md` | Stage 01 row | Review expectations |

## Process

1. Read the informal specification in full.
2. Identify every distinct requirement, rule, and constraint. Flag anything ambiguous.
3. Rewrite the requirements as a hard specification using `spec-format.md` — concrete, testable, unambiguous.
4. Resolve or explicitly mark each ambiguity (assumption stated, or question raised for the human).
5. Subdivide the hard spec into tasks using `task-decomposition.md`. Each task is independently specifiable and small enough to formalize as a few Gherkin scenarios.
6. Number each task (`T-001`, `T-002`, …) and note dependencies between tasks.
7. **[Checkpoint]** Present the hard spec and the task list to the human.
   - Human confirms intent was captured faithfully.
   - Human adds missing tasks, splits or merges tasks, resolves flagged ambiguities.
8. Incorporate feedback; re-number if needed.
9. Run audit checks.
10. Save to `output/`.

## Checkpoint

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 7 | Hard spec + numbered task list with dependencies and flagged ambiguities | Confirm fidelity, add/split/merge tasks, resolve ambiguities |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Full coverage | Every requirement in the informal spec maps to at least one task |
| Testability | Every task states an observable, verifiable outcome |
| No ambiguity left silent | Every ambiguity is either resolved or explicitly raised |
| Task independence | Each task can be specified on its own; dependencies are noted, not tangled |
| Right granularity | No task is too large to express in a handful of Gherkin scenarios |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Hard specification | `output/[spec-slug]-hard-spec.md` | Markdown per `spec-format.md` |
| Task list | `output/[spec-slug]-tasks.md` | Numbered tasks with dependencies |

## Handoff

The Specifier (Stage 02) reads the task list and converts each task to Gherkin. Note any task the human flagged as high-risk so the Specifier gives it extra scenario coverage.
