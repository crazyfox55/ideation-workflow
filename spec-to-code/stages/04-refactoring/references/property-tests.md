# Property-Based Tests

Example-based tests (Stages 02–03) check specific cases. Property tests check that a general rule holds across many generated inputs. The Refactorer adds them to lock in invariants before the code reaches mutation testing.

## What Is a Property

An invariant that must hold for all valid inputs, not just the chosen examples. Common families:

| Property | Shape |
|----------|-------|
| Round-trip | `decode(encode(x)) == x` |
| Idempotence | `f(f(x)) == f(x)` |
| Invariant preservation | `valid(x) ⇒ valid(transform(x))` |
| Commutativity / ordering | `f(a, b) == f(b, a)` where applicable |
| Oracle / model | `f(x)` agrees with a simpler reference implementation |
| Metamorphic | a known change to input causes a known change to output |

## Procedure

1. From the hard spec (`R-XXX`) and the task behavior, list the invariants the code promises.
2. For each invariant, write a property test using the framework in `../../../shared/tech-stack.md`.
3. Define input generators that cover the valid domain, including boundaries.
4. Run the tests; investigate every counterexample.
5. A failing property reveals either a code bug or a misunderstood invariant — fix the code, or correct the property and note why.
6. Get all property tests passing before handoff.

## Quality Rules

- Properties must be **general**, not a single example dressed as a property.
- Generators must reach edge values (empty, min, max, unusual but valid inputs).
- Keep each property focused on one invariant so a failure is diagnosable.
- Preserve any shrinking-derived counterexample as a regression example test.

## Why Before Mutation

Property tests sharply increase the chance of killing mutants in Stage 05: a perturbed operator or boundary tends to violate some invariant across the generated input space. Strong properties here lower the number of survivors — and therefore the compute spent chasing them.
