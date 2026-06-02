# Gherkin Authoring

How the Specifier turns one task (from Stage 01) into a Gherkin `Feature`. The aim is full behavioral coverage of the task's acceptance intent, expressed in business-readable language.

## Procedure

1. Read the task's **Behavior** and **Acceptance intent** bullets.
2. Create one `Feature` named after the task capability.
3. For each acceptance-intent bullet, write at least one `Scenario`.
4. Add scenarios for every boundary value and named error in the underlying requirements.
5. Use `Background` only for setup shared by all scenarios.
6. Use `Scenario Outline` + `Examples` only for true data variation of one behavior.

## Coverage Checklist per Task

- [ ] Happy path
- [ ] Each documented alternate path
- [ ] Each boundary value (min, max, just-inside, just-outside)
- [ ] Each named error condition
- [ ] Any state change or side effect the requirement promises

## Writing Steps

- **Given** — the starting context/state. No actions.
- **When** — the single action under test. Exactly one per scenario.
- **Then** — the observable outcome. Concrete and checkable.
- Keep steps declarative and free of implementation detail (see `../../../shared/gherkin-conventions.md`).

## Risk-Weighted Depth

| Task risk | Scenario depth |
|-----------|----------------|
| Low | Happy path + key errors |
| Medium | Happy + alternates + boundaries + errors |
| High | All of the above, plus explicit edge combinations and adversarial inputs |

## Traceability

Every scenario records, in a comment or the spec-notes coverage map, which requirement (`R-XXX`) and acceptance-intent bullet it covers. This map is what the Coder and Architect later use to find gaps.
