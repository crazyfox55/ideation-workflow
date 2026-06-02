# Stage 05 — Hardening (Architect)

Take the refactored code and its test suite and prove the tests are actually effective, using mutation testing. Run language (code) mutation, cover any uncovered sections, and kill all surviving mutants. Then run Gherkin (spec) mutation and kill those survivors. Then run the entire test suite. When it all passes, hand the results back to the Specifier, Coder, and Refactorer. The human spot-checks the final code.

This is the most CPU-intensive stage and the throughput bottleneck of the pipeline.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../04-refactoring/output/` | Refactored code + full test suite | Subject of mutation |
| Specification | `../02-specification/output/` | Feature files + coverage map | Subject of Gherkin mutation |
| Reference | `references/language-mutation.md` | Full file | Code mutation method |
| Reference | `references/gherkin-mutation.md` | Full file | Spec mutation method |
| Reference | `references/feedback-loop.md` | Full file | Routing results upstream |
| Shared | `../../shared/tech-stack.md` | Mutation + coverage tools/commands | Tooling |
| Config | `../../_config/quality-gates.md` | Stage 05 row + compute budget | Thresholds and cost controls |

## Process

1. Measure coverage. Cover any uncovered sections by routing missing tests through the feedback loop (or adding them per project convention) until coverage meets the threshold.
2. Run **language (code) mutation** (`language-mutation.md`) within the configured scope and budget.
3. **Kill all surviving code mutants** — strengthen or add tests until every mutant is killed or justified as equivalent (in writing).
4. Run **Gherkin (spec) mutation** (`gherkin-mutation.md`).
5. **Kill all surviving Gherkin mutants** — strengthen scenarios/tests until every mutant is killed or justified as equivalent.
6. Run the **entire test suite** (acceptance + unit + property).
7. If anything failed or any survivor required upstream work, produce a feedback report (`feedback-loop.md`) and hand back to Stages 02/03/04; the pipeline loops.
8. When the suite passes with zero unjustified survivors, run the Stage 05 audit.
9. **[Checkpoint]** Present the final code and mutation results for human spot-check.
10. Save the hardening report to `output/`.

## Checkpoint

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 9 | Final code, coverage, mutation results, sampling pointer to high-complexity methods | Spot-check the code; accept or halt and route back |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Coverage | Meets the configured coverage threshold |
| Code mutants | Zero survivors (each killed or justified equivalent in writing) |
| Gherkin mutants | Zero survivors (each killed or justified equivalent in writing) |
| Full suite | 100% passing |
| Loop closed | Every survivor that needed upstream work was routed and resolved |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Hardening report | `output/[task-slug]-hardening.md` | Coverage, code + Gherkin mutation scores, survivors and resolutions |
| Feedback report | `output/[task-slug]-feedback.md` | Items routed to Specifier / Coder / Refactorer |

## Handoff

On success the task is complete (pending the human spot-check). On any survivor or failure, the feedback report drives another pass through Stages 02–04. The loop repeats until the gates pass with no unjustified survivors.

## Compute Note

Mutation runs dominate the pipeline's cost. Honor the scope, parallelism, and cadence settings in `_config/quality-gates.md`. If the budget is exhausted before all mutants are evaluated, record the unfinished scope and resume next pass — never lower the kill threshold to finish faster.
