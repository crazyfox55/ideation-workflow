# Language (Code) Mutation

Mutation testing proves the test suite is effective by deliberately introducing faults ("mutants") into the code and checking that some test fails. A mutant the tests fail to detect is a **survivor** — evidence of a gap in the suite.

## The Idea

1. The tool makes a small, single change to the code (a mutant): flip a comparator, change a boundary, replace a return, delete a statement, alter an arithmetic or boolean operator.
2. It runs the tests against the mutant.
3. If a test fails, the mutant is **killed** (good — the suite caught the fault).
4. If all tests pass, the mutant **survives** (bad — the suite missed it).

Mutation score = killed / (total non-equivalent mutants). The Stage 05 target is **zero survivors**.

## Procedure

1. Before mutating, ensure coverage meets the threshold — mutants in uncovered code always survive, so cover those sections first.
2. Run the code-mutation tool from `../../../shared/tech-stack.md` within the configured scope and budget (`_config/quality-gates.md`).
3. Triage each survivor:
   - **Real gap** → add or strengthen a test that distinguishes the mutant from the original. Route to the Coder (Stage 03) via the feedback loop if it needs a new test, or to the Refactorer if the structure makes it untestable.
   - **Equivalent mutant** → the change cannot alter observable behavior. Justify in writing and record it; equivalent mutants are excluded from the score.
4. Re-run mutation on the affected scope to confirm the survivor is now killed.
5. Repeat until zero unjustified survivors remain.

## Killing a Survivor

A test kills a mutant only if it asserts something the mutation changes. To kill a survivor, add an assertion (or input) that the original passes and the mutant fails. Strengthen weak assertions rather than adding redundant tests.

## Compute Discipline

This is the most expensive step in the pipeline:

- Default to mutating **changed code only**; expand on the configured cadence.
- Use the configured parallelism.
- Reuse incremental results where the tool allows.
- If the budget runs out mid-run, record the remaining scope and resume next pass. Never lower the zero-survivor bar to fit the budget.

## Output

Record the mutation score, the list of survivors, and each resolution (killed-by-test / justified-equivalent) in the hardening report.
