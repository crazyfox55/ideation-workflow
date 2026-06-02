# Hard Specification Format

The hard spec is the bridge between an informal idea and formal Gherkin. It must be concrete enough that a reader can write a test for every statement in it. Vagueness is removed here, not later.

## Document Structure

```markdown
# Hard Spec: [System / Feature Name]

## Purpose
[One paragraph: what this builds and why.]

## Definitions
[Any term that could be misread, defined precisely.]

## Requirements
[Numbered, atomic, testable statements. See below.]

## Constraints
[Performance, security, compatibility, and other non-functional bounds.]

## Out of Scope
[What this explicitly does not cover, to prevent scope creep.]

## Open Questions
[Ambiguities raised for the human, each tagged to the requirement it affects.]
```

## Requirement Rules

- **Atomic** — one rule per requirement. Split compound statements.
- **Testable** — phrased so a pass/fail outcome is observable. "Rejects input over 256 characters with error E_TOO_LONG," not "handles long input gracefully."
- **Unconditional or explicitly conditional** — state the trigger condition plainly ("When X, the system shall Y").
- **Bounded** — every limit, range, and edge value is a concrete number or set.

## Requirement Format

```markdown
### R-XXX: [Short title]
The system shall [observable behavior] when [condition], producing [outcome].

- **Boundaries:** [explicit edge values]
- **Errors:** [named error conditions and how they surface]
- **Source:** [which line/idea of the informal spec this came from]
```

## From Informal to Hard

| Informal phrasing | Hardened requirement |
|-------------------|----------------------|
| "It should be fast" | "Responds within 200 ms at the 95th percentile under N concurrent requests" |
| "Handle bad input" | "Rejects malformed input with error E_INVALID and makes no state change" |
| "Users can search" | "Returns all records whose name contains the query, case-insensitive, max 50 results" |

Every hardened requirement traces back to the informal source so the human can verify nothing was invented or dropped.
