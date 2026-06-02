# Acceptance Tests from Gherkin

The Coder turns each pruned scenario into an executable acceptance test. These tests are the contract: they prove the system does what Stage 02 specified, in the language Stage 01 intended.

## One Scenario, One Test

Each `Scenario` (and each `Examples` row of a `Scenario Outline`) becomes exactly one executable test. The test's assertions come straight from the `Then` steps.

## Step Bindings

- **Given** → arrange the starting state described, with no real action.
- **When** → invoke the single behavior under test through a public entry point.
- **Then** → assert the concrete outcome. One scenario's `Then`s assert one behavior.

Bind steps to the smallest stable public surface. Avoid reaching into internals — acceptance tests should survive refactoring (Stage 04) and only fail when behavior changes.

## Rules

- Write the binding so the test **fails first** (the behavior does not yet exist). Confirm the failure, then proceed.
- Keep step definitions thin: translate Gherkin to a call and an assertion, nothing more.
- Do not weaken an assertion to make a test pass — fix the code instead.
- Reuse step definitions across scenarios where the wording matches, per `../../../shared/gherkin-conventions.md`.

## Traceability

Each acceptance test references the scenario and requirement (`R-XXX`) it covers, mirroring the Stage 02 coverage map. The Architect (Stage 05) uses this mapping to detect uncovered behavior and to drive Gherkin mutation.
