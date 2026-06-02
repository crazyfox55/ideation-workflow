# Unit Test Design

After acceptance tests pin behavior at the boundary, unit tests pin the behavior of individual units. They are fast, isolated, and precise about where a failure lives.

## When to Write a Unit

Write a unit test for any unit that carries logic an acceptance test cannot localize: branching, calculation, parsing, validation, state transitions. Trivial pass-through code does not need its own unit test.

## Design Rules

- **Isolated** — no network, disk, clock, or shared global state unless that is the unit under test. Use test doubles for collaborators.
- **One reason to fail** — each test targets a single behavior of the unit.
- **Behavioral name** — the name states the expected outcome (see `../../../shared/testing-conventions.md`).
- **Arrange–Act–Assert** — clear three-part structure.

## Coverage Aim

Unit tests should exercise every branch and boundary inside a unit:

- Each side of every conditional.
- Each loop's zero, one, and many cases.
- Each error path and guard clause.
- Each boundary value of every input range.

This branch-level coverage is what later lets the Refactorer drive CRAP down and gives the Architect's mutation testing real mutants to kill.

## Red Before Green

Every unit test must be observed failing before the code that satisfies it is written or changed. A test that has never failed proves nothing.

## Relationship to Mutation

A strong unit test fails when the unit's logic is perturbed. If Stage 05 reports a surviving mutant inside a unit, the gap is usually a missing or weak unit test here — that is the feedback the Coder receives.
