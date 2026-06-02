# Spec-to-Code Workflow

A staged transformation pipeline that takes informal, hand-written specifications and drives them all the way to hardened, mutation-tested code. Each stage is owned by a single agent role. Human involvement is highest at intake and decreases at every subsequent stage, until the human only spot-checks the final code.

This workspace follows the Interpretable Context Methodology (ICM): folder structure is the agent architecture. One agent reads the right files at the right moment; the folder hierarchy is the orchestration logic.

## Folder Map

```
spec-to-code/
├── CLAUDE.md                          (you are here)
├── CONTEXT.md                         (task routing)
├── setup/
│   └── questionnaire.md               (one-time onboarding)
├── _config/
│   ├── quality-gates.md               (thresholds: CRAP, coverage, mutation kill rates)
│   └── human-interaction-policy.md    (who reviews what, and when)
├── shared/
│   ├── agent-roles.md                 (role definitions and handoff protocol)
│   ├── tech-stack.md                  (languages, frameworks, tooling)
│   ├── testing-conventions.md         (test layout, naming, run commands)
│   └── gherkin-conventions.md         (feature file style and structure)
└── stages/
    ├── 01-intake/                     (informal spec → hard spec → tasks)
    │   ├── CONTEXT.md
    │   ├── references/
    │   │   ├── spec-format.md          (hardened specification format)
    │   │   └── task-decomposition.md   (how to subdivide into tasks)
    │   └── output/
    ├── 02-specification/              (specifier: tasks → Gherkin, pruned)
    │   ├── CONTEXT.md
    │   ├── references/
    │   │   ├── gherkin-authoring.md    (converting a task to Gherkin)
    │   │   └── gherkin-pruning.md      (removing redundant scenarios)
    │   └── output/
    ├── 03-implementation/             (coder: acceptance + unit tests → code)
    │   ├── CONTEXT.md
    │   ├── references/
    │   │   ├── acceptance-tests.md     (Gherkin → executable acceptance tests)
    │   │   ├── unit-tests.md           (unit test design)
    │   │   └── tdd-cycle.md            (red-green order of operations)
    │   └── output/
    ├── 04-refactoring/                (refactorer: CRAP ≤6, dedup, property tests)
    │   ├── CONTEXT.md
    │   ├── references/
    │   │   ├── crap-reduction.md       (reducing the CRAP metric)
    │   │   ├── duplication-rules.md    (detecting and removing duplication)
    │   │   └── property-tests.md       (writing property-based tests)
    │   └── output/
    └── 05-hardening/                  (architect: mutation testing + feedback loop)
        ├── CONTEXT.md
        ├── references/
        │   ├── language-mutation.md    (code mutation, killing survivors)
        │   ├── gherkin-mutation.md     (spec mutation, killing survivors)
        │   └── feedback-loop.md        (handing results back upstream)
        └── output/
```

## Naming

- Folders and files: `lowercase-with-hyphens`
- Stage folders: zero-padded `01-`, `02-`, etc.
- Output artifacts: `[task-slug]-[artifact-type].md` (or the relevant source/test file)

## Pipeline at a Glance

```
informal handwritten spec
        │
        ▼
  01-intake          hard spec, subdivided into tasks   [HUMAN: review tasks]
        │
        ▼
  02-specification   specifier: task → Gherkin → prune   [HUMAN: spot-check Gherkin]
        │
        ▼
  03-implementation  coder: acceptance → unit → code      (tests pass → hand off)
        │
        ▼
  04-refactoring     refactorer: CRAP ≤6, dedup, props    (props pass → hand off)
        │
        ▼
  05-hardening       architect: language + Gherkin        [HUMAN: spot-check code]
                     mutation, kill survivors, full suite
        │
        └──── feedback ──► back to specifier, coder, refactorer
```

Human interaction decreases with each stage. The transformation runs from informal to formal through managed stages.

## Cost Note

Mutation testing in Stage 05 is CPU intensive and is the limiting factor for throughput. Raw compute, not human time, gates the pipeline. See `_config/quality-gates.md` for scope controls.

## Triggers

| Keyword | Action |
|---------|--------|
| `setup` | Run onboarding questionnaire in `setup/questionnaire.md` |
| `status` | Show pipeline completion for the current task |
| `intake` | Start Stage 01 with a new informal specification |
