# Testing Conventions

Shared rules for how tests are organized, named, and run across Stages 03, 04, and 05. The goal is that any role can find, read, and execute any test without guessing.

## Test Layers

| Layer | Source | Purpose | Stage that writes it |
|-------|--------|---------|----------------------|
| Acceptance | Gherkin features | Prove the task behaves as specified | 03 (Coder) |
| Unit | Code under test | Prove each unit behaves in isolation | 03 (Coder) |
| Property | Invariants | Prove general properties hold over many inputs | 04 (Refactorer) |

## Layout

- Acceptance tests map one-to-one to feature files from Stage 02.
- Unit tests live next to (or mirror) the code they exercise, per project convention.
- Property tests are grouped by the invariant they protect.

## Naming

- Test names describe behavior, not implementation: `returns_empty_list_when_no_matches`, not `test_func_1`.
- One assertion of intent per test where practical.
- A failing test must name the expected versus actual outcome clearly.

## Order of Authoring (Stage 03)

1. Acceptance tests first, derived directly from the pruned Gherkin.
2. Unit tests second.
3. Production code last — written to make the failing tests pass.

A test is never written to pass trivially. Each test must fail before the code that satisfies it exists (red before green). See `stages/03-implementation/references/tdd-cycle.md`.

## Passing Bar

| Gate | Condition |
|------|-----------|
| Acceptance | All scenarios from the pruned Gherkin pass |
| Unit | All unit tests pass |
| Property | All property tests pass (Stage 04 onward) |
| Full suite | Every layer passes together (Stage 05) |

Run commands are defined in `tech-stack.md`. Thresholds (coverage, CRAP, mutation kill rate) are in `_config/quality-gates.md`.
