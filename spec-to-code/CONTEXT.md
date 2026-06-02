# Spec-to-Code Workflow — Task Routing

## What This Workspace Does

Transforms an informal, hand-written specification into hardened, mutation-tested code through five managed stages. Each stage is owned by one agent role and communicates with the next through plain files in its `output/` folder. Human review is heaviest at the start and lightens at every step.

## Stage Routing

| You want to... | Go to |
|-----------------|-------|
| Turn an informal spec into hard specs subdivided into tasks | `stages/01-intake/CONTEXT.md` |
| Convert tasks into Gherkin and prune it (specifier) | `stages/02-specification/CONTEXT.md` |
| Write acceptance tests, unit tests, then code (coder) | `stages/03-implementation/CONTEXT.md` |
| Reduce CRAP and duplication, add property tests (refactorer) | `stages/04-refactoring/CONTEXT.md` |
| Run language + Gherkin mutation and the full suite (architect) | `stages/05-hardening/CONTEXT.md` |

## Shared Resources

| Resource | Location | Used by |
|----------|----------|---------|
| Agent roles & handoff protocol | `shared/agent-roles.md` | All stages |
| Tech stack & tooling | `shared/tech-stack.md` | Stages 02–05 |
| Testing conventions | `shared/testing-conventions.md` | Stages 03–05 |
| Gherkin conventions | `shared/gherkin-conventions.md` | Stages 02, 03, 05 |
| Quality gates (CRAP, coverage, mutation) | `_config/quality-gates.md` | Stages 04, 05 |
| Human-interaction policy | `_config/human-interaction-policy.md` | All stages |

## Pipeline Flow

```
informal handwritten spec
        │
        ▼
  01-intake ──── hard spec, subdivided into reviewable tasks
        │            [HUMAN reviews tasks]
        ▼
  02-specification ──── specifier: task → Gherkin → prune Gherkin
        │            [HUMAN spot-checks Gherkin]
        ▼
  03-implementation ──── coder: acceptance tests → unit tests → code (all pass)
        │
        ▼
  04-refactoring ──── refactorer: CRAP ≤6, remove duplication, property tests pass
        │
        ▼
  05-hardening ──── architect: language mutation + Gherkin mutation, kill survivors,
        │            run full suite
        │            [HUMAN spot-checks code]
        │
        └──── feedback ──► specifier (02), coder (03), refactorer (04)
```

## Handoff Contract

Each stage reads the most recent artifacts from the previous stage's `output/` folder and writes its own artifacts to its own `output/` folder. The architect stage additionally writes a feedback report that is consumed by Stages 02, 03, and 04 on the next pass. See `shared/agent-roles.md` for the full handoff protocol.
