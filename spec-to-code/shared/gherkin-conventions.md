# Gherkin Conventions

Shared rules for how feature files are written and read. Used by the Specifier (Stage 02, authoring), the Coder (Stage 03, deriving acceptance tests), and the Architect (Stage 05, Gherkin mutation).

## Structure

- One `Feature` per task from Stage 01.
- Each `Scenario` covers exactly one observable behavior.
- Use `Scenario Outline` with `Examples` only for genuine data variation of the same behavior, not to pad coverage.
- `Background` holds setup shared by every scenario in the feature — nothing else.

## Style

- **Declarative, not imperative.** Describe *what* the system does, not *which buttons are clicked*.
- **Given** establishes context, **When** performs the single action under test, **Then** asserts the outcome.
- One `When` per scenario. Multiple `When`s usually means two scenarios.
- Concrete, business-readable language. No code, selectors, or internal identifiers in steps.

## Coverage Intent

Each scenario should map to a distinct rule, branch, or edge case in the task. The set of scenarios for a task should cover:

- The happy path
- Each documented alternative path
- Each boundary and error condition named in the hard spec

## Anti-Patterns to Avoid

| Anti-pattern | Why it hurts |
|--------------|--------------|
| Two scenarios asserting the same outcome | Redundant; pruned in Stage 02 |
| Imperative UI step soup | Brittle, unreadable, hard to mutate meaningfully |
| Scenarios with multiple unrelated `Then`s | Hides which behavior actually failed |
| Vague steps ("it works correctly") | Cannot be turned into a real assertion |

## Relationship to Mutation (Stage 05)

Gherkin mutation perturbs scenarios (e.g., altering a `Then` outcome or a boundary value) and checks the test suite notices. Scenarios written per these conventions — one behavior, concrete assertion — are the ones that reliably kill Gherkin mutants. Vague or redundant scenarios produce survivors and are routed back to the Specifier.
