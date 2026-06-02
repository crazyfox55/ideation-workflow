# TDD Cycle

The order of operations the Coder follows. Tests are written before the code that satisfies them, in a strict red-green-refactor rhythm. (Structural refactoring for metrics is Stage 04's job; the "refactor" beat here is only local cleanup that keeps tests green.)

## Order Across the Stage

1. **Acceptance tests first** — derived from the pruned Gherkin. Run them; they fail.
2. **Unit tests second** — for the units required to satisfy the acceptance tests. Run them; they fail.
3. **Code last** — written to make the failing tests pass.

## The Inner Loop

For each behavior:

```
RED    → write a failing test that expresses the behavior
GREEN  → write the minimum code to make it pass
CLEAN  → tidy locally without changing behavior; keep all tests green
```

Repeat until the behavior is fully covered, then move to the next.

## Rules

- **Never write code without a failing test demanding it.**
- **Never write a test that passes on first run** — confirm red before green.
- **Minimum code to green** — do not add behavior no test requires; that behavior would be untested.
- **Keep the suite green** between behaviors. A red suite is never handed off.

## Exit Condition

The stage is done when:

- Every pruned scenario has a passing acceptance test.
- Every logic-bearing unit has passing unit tests.
- The full Stage 03 suite is green (see `../../../_config/quality-gates.md`).

Only then does the Coder hand off to the Refactorer. Structural quality (CRAP, duplication) is deliberately *not* fixed here — that is Stage 04, which relies on this green suite as its safety net.
