# Gherkin (Spec) Mutation

Code mutation tests whether the tests catch code faults. Gherkin mutation tests whether the suite catches **specification** faults — it perturbs the scenarios and checks that the acceptance tests built from them actually depend on what the scenario says. A Gherkin mutant that survives means a scenario is not really being enforced.

## The Idea

1. Apply a small change to a feature file: alter a `Then` outcome, shift a boundary value in `Given`/`Examples`, negate a condition, swap an expected error, or drop a step.
2. Regenerate or re-bind the acceptance test for that scenario and run the suite.
3. If a test now fails, the Gherkin mutant is **killed** (the scenario is genuinely enforced).
4. If everything still passes, the mutant **survives** (the scenario is decorative — its wording does not affect any assertion).

## Why It Matters

A scenario can read perfectly yet protect nothing if its acceptance test ignores the meaningful part of it. Gherkin mutation finds scenarios that are not pulling their weight — exactly the weak or redundant scenarios the Stage 02 pruning aimed to prevent.

## Procedure

1. Run the Gherkin-mutation tool/script from `../../../shared/tech-stack.md` over the pruned feature files.
2. Triage each survivor:
   - **Weak binding** → the acceptance test ignores the mutated detail. Strengthen the test → route to the Coder (Stage 03).
   - **Weak or vague scenario** → the scenario itself is imprecise. Rewrite it → route to the Specifier (Stage 02).
   - **Equivalent mutant** → the change does not alter intended behavior. Justify in writing and record it.
3. Re-run on the affected scenarios to confirm the survivor is killed.
4. Repeat until zero unjustified survivors remain.

## Relationship to Conventions

Scenarios written per `../../../shared/gherkin-conventions.md` — one behavior, concrete assertion — are the ones that reliably kill Gherkin mutants. Persistent survivors are a signal to tighten the conventions or the pruning, not to suppress the mutation.

## Output

Record the Gherkin mutation score, survivors, and resolutions (killed / routed / justified-equivalent) in the hardening report, and list routed items in the feedback report.
