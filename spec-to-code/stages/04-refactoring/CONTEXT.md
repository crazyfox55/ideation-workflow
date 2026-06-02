# Stage 04 — Refactoring (Refactorer)

Take the passing implementation from Stage 03 and improve its structure without changing behavior: drive every method's CRAP score to 6 or below, remove duplication, then write property tests and get them passing. Hand off to the Architect. No human review during this stage — it is gated by metrics and property tests.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../03-implementation/output/` | Code + green test suite + impl notes | What to refactor |
| Reference | `references/crap-reduction.md` | Full file | Lowering the CRAP metric |
| Reference | `references/duplication-rules.md` | Full file | Detecting and removing duplication |
| Reference | `references/property-tests.md` | Full file | Writing property-based tests |
| Shared | `../../shared/tech-stack.md` | Complexity, duplication, property tools | Tooling and commands |
| Config | `../../_config/quality-gates.md` | Stage 04 row | Thresholds |
| Feedback (loop) | `../05-hardening/output/` | Feedback report, if present | Structural weaknesses to fix |

## Process

1. Read the code and run the existing suite from `../03-implementation/output/` — confirm it is green before touching anything.
2. Measure CRAP per method (`crap-reduction.md`). For every method above 6, reduce complexity and/or raise coverage until it is ≤6. Keep tests green after each change.
3. Detect duplication (`duplication-rules.md`) and remove it, keeping tests green after each change.
4. Write **property tests** for the invariants the code must uphold (`property-tests.md`). Run them; get them to pass.
5. If a Stage 05 feedback report exists, address the named structural weaknesses.
6. Re-run the full Stage 03 suite plus the new property tests — all must pass.
7. Run the Stage 04 audit.
8. Save refactored code, property tests, and a metrics report to `output/`.

## Audit

| Check | Pass Condition |
|-------|---------------|
| CRAP bound | Every method scores ≤ 6 |
| Duplication | No duplicated block above the configured threshold |
| Behavior preserved | All Stage 03 acceptance + unit tests still pass |
| Property tests | All property tests pass |
| Feedback closed | Every Stage 05 structural flag is addressed (if a report exists) |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Refactored code | `output/` (or project tree) | Target language |
| Property tests | `output/` (or project tree) | Per `tech-stack.md` property framework |
| Metrics report | `output/[task-slug]-metrics.md` | CRAP before/after, duplication, property results |

## Handoff

The Architect (Stage 05) runs mutation testing on this code and its now-richer test suite. Lower complexity and added property tests make mutants easier to kill, reducing the compute cost of Stage 05.
