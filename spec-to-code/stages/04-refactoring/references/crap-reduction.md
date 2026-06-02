# CRAP Reduction

CRAP (Change Risk Anti-Patterns) measures how risky a method is to change. The Refactorer drives every method to a CRAP score of 6 or below.

## The Metric

For a method `m`:

```
CRAP(m) = comp(m)^2 × (1 − cov(m))^3 + comp(m)
```

- `comp(m)` = cyclomatic complexity of the method.
- `cov(m)` = fraction of `m` covered by tests (0.0–1.0).

Two ways the score gets high: the method is complex, or it is undertested, or both. The cubed `(1 − cov)` term means coverage gaps on complex methods dominate.

## Reaching ≤ 6

There are exactly two levers:

1. **Lower complexity** — fewer independent paths.
2. **Raise coverage** — exercise more of the existing paths.

Reference values: a method with complexity 5 needs ~75% coverage to hit 6; complexity 10 cannot reach 6 by coverage alone and must be simplified.

## Complexity-Lowering Moves (behavior-preserving)

- Extract a cohesive block into a well-named method.
- Replace nested conditionals with guard clauses / early returns.
- Replace a conditional dispatch with polymorphism or a lookup table.
- Decompose a long method along its responsibilities.

## Coverage-Raising Moves

- Add unit tests for uncovered branches (coordinate with the Stage 03 conventions).
- Cover error and boundary paths the original tests skipped.

## Rules

- **Behavior must not change.** Run the green suite after every move; if it breaks, the change altered behavior — revert and redo.
- **Measure, don't guess.** Use the complexity/coverage tools from `../../../shared/tech-stack.md`; record before/after numbers.
- Prefer lowering complexity over merely chasing coverage — simpler methods are also easier for Stage 05 to mutate-test cheaply.

## Output

Record per-method CRAP before and after in the Stage 04 metrics report so the improvement is auditable.
