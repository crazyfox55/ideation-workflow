# Feedback Loop

When the Architect finishes a pass, it hands the results back to the Specifier, Coder, and Refactorer. This is the one cross-stage loop in the pipeline: it closes gaps that mutation testing exposes and repeats until the Stage 05 gates pass with no unjustified survivors.

## What Triggers Feedback

- A surviving code mutant that needs a new or stronger test.
- A surviving Gherkin mutant (weak scenario or weak binding).
- An uncovered code section that coverage alone cannot close.
- A structural weakness that makes some behavior untestable.

## Routing

| Finding | Routed to | Why |
|---------|-----------|-----|
| Weak or vague scenario | **Specifier (Stage 02)** | The specification, not the test, is imprecise |
| Missing test or untested code path | **Coder (Stage 03)** | A test must be added/strengthened to kill the mutant |
| Structure makes a mutant unkillable | **Refactorer (Stage 04)** | The code must be reshaped before it can be tested |
| Mutant cannot change behavior | **No one** | Justify as equivalent, record, exclude from score |

## The Feedback Report

Written to `output/[task-slug]-feedback.md`. For each item:

```markdown
### F-XXX
**Survivor / gap:** [code mutant, Gherkin mutant, or uncovered section]
**Evidence:** [the mutation, file/method, why tests missed it]
**Routed to:** [Stage 02 / 03 / 04]
**Action requested:** [the specific change needed to kill it]
```

## The Loop

```
Architect (05) finds survivors
        │
        ├─► Specifier (02): fix scenarios
        ├─► Coder (03): add/strengthen tests
        └─► Refactorer (04): reshape for testability
                    │
                    ▼
        Architect (05) re-runs mutation on the affected scope
                    │
        survivors remain? ── yes ──► loop again
                    │
                   no
                    ▼
        full suite passes → done (pending human spot-check)
```

## Termination

The loop ends when language mutation, Gherkin mutation, and the full suite all pass with zero unjustified survivors. Each item closes as **killed-by-test**, **fixed-scenario**, **refactored**, or **justified-equivalent** — every feedback item must reach one of these states before the task is complete.

## Compute Awareness

Because each loop re-runs mutation, keep iterations cheap: route precisely, re-mutate only the affected scope, and batch related fixes before re-running. Imprecise routing wastes the pipeline's scarcest resource — compute.
