# Stage 03 — Implementation (Coder)

Take the pruned feature files from Stage 02 and build the working code, test-first. Write acceptance tests from the Gherkin, then unit tests, then the code that makes them pass. When every test is green, hand off to the Refactorer. No human review during this stage — it is gated by passing tests.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../02-specification/output/` | Pruned feature files + coverage map | What to build |
| Reference | `references/acceptance-tests.md` | Full file | Gherkin → acceptance tests |
| Reference | `references/unit-tests.md` | Full file | Unit test design |
| Reference | `references/tdd-cycle.md` | Full file | Order of operations |
| Shared | `../../shared/testing-conventions.md` | Full file | Test layout, naming, run commands |
| Shared | `../../shared/tech-stack.md` | Full file | Frameworks and commands |
| Config | `../../_config/quality-gates.md` | Stage 03 row | Passing bar |
| Feedback (loop) | `../05-hardening/output/` | Feedback report, if present | Missing tests/paths to add |

## Process

1. Read the feature files and coverage map from `../02-specification/output/`.
2. Write executable **acceptance tests** directly from each scenario (`acceptance-tests.md`). Confirm they fail.
3. Write **unit tests** for the units needed to satisfy those acceptance tests (`unit-tests.md`). Confirm they fail.
4. Write the **production code** to make the failing tests pass, following the red-green order in `tdd-cycle.md`.
5. If a Stage 05 feedback report exists, add the specific missing tests or cover the named code paths.
6. Run the acceptance and unit suites until all pass (commands from `tech-stack.md`).
7. Run the Stage 03 audit.
8. Save code and tests to `output/` (or the project tree per `testing-conventions.md`).

## Audit

| Check | Pass Condition |
|-------|---------------|
| Acceptance coverage | Every scenario has a corresponding acceptance test |
| Red-before-green | Each test was observed failing before its code existed |
| All green | 100% of acceptance and unit tests pass |
| No dead behavior | No production code exists that no test exercises |
| Feedback closed | Every Stage 05 flagged path/test is addressed (if a report exists) |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Acceptance tests | `output/` (or project tree) | Per `tech-stack.md` BDD framework |
| Unit tests | `output/` (or project tree) | Per `tech-stack.md` unit framework |
| Production code | `output/` (or project tree) | Target language |
| Implementation notes | `output/[task-slug]-impl-notes.md` | What was built, test→code map, run results |

## Handoff

The Refactorer (Stage 04) reduces CRAP and duplication and adds property tests. It relies on the green test suite as its safety net, so the suite must be fully passing before handoff.
