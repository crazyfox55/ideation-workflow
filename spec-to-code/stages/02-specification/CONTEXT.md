# Stage 02 — Specification (Specifier)

Take the tasks from Stage 01 and convert each into Gherkin, then prune the Gherkin to a tight, non-redundant set of scenarios. Hand the pruned feature files to the Coder. The human spot-checks the Gherkin — sampling, not full review.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../01-intake/output/` | Most recent task list + hard spec | What to specify |
| Reference | `references/gherkin-authoring.md` | Full file | Task → Gherkin method |
| Reference | `references/gherkin-pruning.md` | Full file | How to remove redundant scenarios |
| Shared | `../../shared/gherkin-conventions.md` | Full file | Feature file style |
| Feedback (loop) | `../05-hardening/output/` | Feedback report, if present | Scenarios the architect found weak |

## Process

1. Read the task list from `../01-intake/output/`.
2. For each task, author a `Feature` with scenarios covering its acceptance intent, following `gherkin-authoring.md` and `gherkin-conventions.md`.
3. Cover happy path, alternates, boundaries, and named errors. Give high-risk tasks deeper coverage.
4. Prune: remove redundant or overlapping scenarios per `gherkin-pruning.md`, keeping one behavior per scenario.
5. If a feedback report exists from Stage 05, address each flagged scenario (strengthen, add, or replace).
6. **[Checkpoint]** Present the pruned feature files for human spot-check.
   - Human samples scenarios for fidelity to intent and flags drift.
7. Incorporate any flagged corrections.
8. Run audit checks.
9. Save to `output/`.

## Checkpoint

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 6 | Pruned feature files, with a sampling pointer to edge-case scenarios | Spot-check fidelity, flag drift |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Task coverage | Every task has a feature; every acceptance-intent bullet maps to a scenario |
| One behavior per scenario | No scenario asserts two unrelated outcomes |
| No redundancy | No two scenarios assert the same behavior after pruning |
| Convention compliance | Every feature follows `gherkin-conventions.md` |
| Feedback closed | Every Stage 05 flagged scenario is addressed (if a report exists) |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Pruned feature files | `output/[task-slug].feature` | Gherkin |
| Specification notes | `output/[spec-slug]-spec-notes.md` | Coverage map: task → scenarios, pruning decisions |

## Handoff

The Coder (Stage 03) writes acceptance tests directly from these feature files. The coverage map tells the Coder which behaviors each scenario protects.
