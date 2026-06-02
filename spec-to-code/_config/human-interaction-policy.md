# Human-Interaction Policy

Defines who reviews what, and when. The defining property of this pipeline is that human involvement decreases monotonically from Stage 01 to Stage 05. Early stages are collaborative; later stages are autonomous and gated by machine-checkable criteria.

## Interaction by Stage

| Stage | Mode | What the human does | Blocking? |
|-------|------|---------------------|-----------|
| 01 Intake | **Review** | Read the full hard spec and task breakdown; confirm intent was captured; add or split tasks | Yes — pipeline waits |
| 02 Specification | **Spot-check** | Sample a subset of Gherkin scenarios for fidelity; flag drift | No — sampling, not full review |
| 03 Implementation | **None** | — | No — gated by passing tests |
| 04 Refactoring | **None** | — | No — gated by metrics + property tests |
| 05 Hardening | **Spot-check** | Sample the final code; confirm it reads as intended | No — sampling, not full review |

## Why It Decreases

Each stage converts a softer artifact into a harder one and adds machine-checkable guarantees:

- After Stage 01 the spec is concrete enough to formalize.
- After Stage 02 intent is encoded as executable scenarios.
- After Stage 03 behavior is pinned by passing tests.
- After Stage 04 structure is bounded by metrics and properties.
- After Stage 05 the test suite itself is proven effective by mutation.

By the end, machine gates have replaced most of the human judgment that was needed at intake. The human's remaining job is to confirm, not to construct.

## Spot-Check Sizing

| Stage | Default sample |
|-------|----------------|
| 02 | `{{GHERKIN_SPOTCHECK_RATE}}` of scenarios, biased toward edge cases |
| 05 | `{{CODE_SPOTCHECK_RATE}}` of changed files, biased toward high-complexity methods |

## Escalation

If a spot-check reveals a systematic problem (not a one-off), the human halts the pipeline and routes the task back to the offending stage. A one-off issue is logged and fixed in place without halting.
