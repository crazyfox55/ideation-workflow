# Gherkin Pruning

After authoring, the scenario set is often redundant. Pruning removes overlap so that each surviving scenario protects a distinct behavior. A lean suite is faster to run and far more meaningful to mutate in Stage 05.

## Goal

One behavior, one scenario. If two scenarios fail for the same reason, one of them is redundant.

## Pruning Rules

| Keep | Remove |
|------|--------|
| A scenario that uniquely exercises a behavior, branch, or edge value | A scenario whose failure is always implied by another's |
| The clearest expression of a behavior | Duplicate phrasings of the same behavior |
| Distinct boundary values | Repeated interior values that add no new branch |
| A representative row in an `Examples` table | Rows that exercise the same equivalence class |

## Procedure

1. Group scenarios by the behavior/branch they target.
2. Within each group, keep the single clearest scenario; remove the rest.
3. Collapse `Examples` rows to one per equivalence class (plus each boundary).
4. Verify no behavior lost its only scenario — coverage must not shrink.
5. Record every removal and its reason in the spec-notes coverage map.

## Equivalence Classes

For ranges, test one interior value plus both boundaries. Additional interior values are pruned: they share an equivalence class and add no branch coverage.

## What Pruning Must Never Do

- Drop the only scenario covering a requirement.
- Remove a boundary or error scenario to save time.
- Merge two genuinely different behaviors into one scenario.

Pruning reduces redundancy, never coverage. If in doubt, keep the scenario and note the uncertainty for the Stage 02 spot-check.
