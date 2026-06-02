# Duplication Rules

The Refactorer removes duplication so each piece of knowledge has a single, authoritative representation. Less duplication means fewer places a future change can go wrong — and fewer mutants for Stage 05 to evaluate.

## What Counts as Duplication

- **Literal** — identical code blocks.
- **Structural** — same shape with different names/values.
- **Knowledge** — the same rule, constant, or formula expressed in more than one place, even if the code differs.

Knowledge duplication is the most important to remove; it is the source of bugs where one copy is updated and another is not.

## Detection

Use the duplication tool from `../../../shared/tech-stack.md`. Treat any block above the configured threshold (`_config/quality-gates.md`) as a finding. Also review by hand for knowledge duplication the tool cannot see.

## Removal Moves (behavior-preserving)

- Extract the duplicated block into a single shared function/method.
- Hoist a repeated constant or formula into one named definition.
- Parameterize near-duplicates that differ only in data.
- Introduce a small abstraction when the same structure recurs.

## Restraint

- Do **not** merge code that is only *coincidentally* similar. If two blocks would evolve independently, leaving them separate is correct — note the decision.
- Do not create an awkward abstraction just to satisfy the tool. Readability wins; record any intentional, justified duplication.

## Rules

- Behavior must not change. Run the green suite after every extraction.
- Removing duplication often also lowers complexity, helping the CRAP target — but verify both independently.

## Output

List each duplication finding and its resolution (removed / justified) in the Stage 04 metrics report.
