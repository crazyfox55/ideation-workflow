# Task Decomposition

How to subdivide a hard specification into tasks. A task is the unit that flows through Stages 02–05. Right-sizing tasks here makes every downstream stage cheaper and the human review tractable.

## What Makes a Good Task

- **Independently specifiable** — can be expressed as Gherkin without depending on the internals of another task.
- **Small** — expressible in a handful of scenarios (roughly 3–8). If it needs many more, split it.
- **Behavior-shaped** — corresponds to something the system *does*, not a layer or file.
- **Single responsibility** — one cohesive capability per task.

## Procedure

1. Group related requirements (`R-XXX`) by the capability they describe.
2. Make each group a candidate task.
3. Split any candidate that mixes unrelated behaviors or is too large for a few scenarios.
4. Merge candidates that cannot be specified or tested apart from each other.
5. Record dependencies (`T-002 depends on T-001`) without merging the tasks.

## Task Format

```markdown
### T-XXX: [Capability title]
**Covers requirements:** R-XXX, R-YYY
**Depends on:** [T-NNN or none]
**Risk:** [low / medium / high — drives downstream scenario depth]

**Behavior:** [One paragraph describing what this task makes the system do.]

**Acceptance intent:**
- [Bullet per expected behavior the Gherkin must cover]
- [Include happy path, alternates, boundaries, errors]
```

## Sizing Heuristics

| Symptom | Action |
|---------|--------|
| Task needs >8 scenarios to cover | Split it |
| Two tasks always change together | Merge them |
| A task references another's internal step | Re-cut the boundary along behavior |
| A task has no observable outcome | It is not a task — fold it into one that does |

## Dependency Notes

Dependencies are recorded so Stage 02 can order Gherkin authoring and Stage 03 can sequence implementation. They never justify collapsing two distinct behaviors into one task.
