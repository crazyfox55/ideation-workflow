# Quality Gates

The thresholds each stage must satisfy before it may hand off. These are the formal acceptance criteria of the pipeline. Values in placeholders are set during onboarding.

## Stage 03 — Implementation (Coder)

| Gate | Threshold |
|------|-----------|
| Acceptance tests passing | 100% of pruned Gherkin scenarios |
| Unit tests passing | 100% |

## Stage 04 — Refactoring (Refactorer)

| Gate | Threshold |
|------|-----------|
| CRAP score per method | ≤ 6 |
| Duplication | No duplicated block above `{{DUPLICATION_THRESHOLD}}` (lines/tokens) |
| Property tests passing | 100% |
| Existing acceptance + unit tests | Still 100% (no regression) |

**CRAP** = Change Risk Anti-Patterns. For a method it combines cyclomatic complexity with test coverage: `CRAP(m) = comp(m)^2 × (1 − cov(m))^3 + comp(m)`. A score of 6 or below is reached by lowering complexity, raising coverage, or both.

## Stage 05 — Hardening (Architect)

| Gate | Threshold |
|------|-----------|
| Code line/branch coverage | ≥ `{{COVERAGE_THRESHOLD}}`% |
| Surviving code mutants | 0 (all killed or justified as equivalent) |
| Surviving Gherkin mutants | 0 (all killed or justified as equivalent) |
| Full test suite | 100% passing |

A surviving mutant may only be closed as **equivalent** with a written justification recorded in the stage output. Otherwise it must be killed by adding or strengthening a test/scenario via the feedback loop.

## Compute Budget

Mutation testing is the most CPU-intensive step in the pipeline and is the throughput bottleneck. Control cost with:

- **Scope:** `{{MUTATION_SCOPE}}` — mutate only changed files/modules by default.
- **Parallelism:** `{{MUTATION_PARALLELISM}}` workers.
- **Incremental runs:** reuse prior results where the tooling supports it; full runs on a cadence of `{{FULL_MUTATION_CADENCE}}`.

When the budget is exhausted before all mutants are evaluated, record the unfinished scope in the stage output and resume on the next pass rather than lowering the kill threshold.
