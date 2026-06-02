# Spec-to-Code Workflow

A five-stage AI workflow that takes an informal, hand-written specification and drives it all the way to hardened, mutation-tested code. Built on the [Interpretable Context Methodology (ICM)](https://github.com/RinDig/Model-Workspace-Protocol-MWP-) — folder structure as agent architecture.

No framework. No orchestration code. Just folders, markdown files, and one AI agent reading the right context at the right moment.

This is an exercise in transformation from the informal to the formal through managed stages, with human interaction decreasing at every step.

---

## What It Does

```
Informal handwritten spec
        │
        ▼
  01 Intake ──────────────  Harden the spec, subdivide into tasks      [review]
        │
        ▼
  02 Specification ────────  Specifier: task → Gherkin → prune          [spot-check]
        │
        ▼
  03 Implementation ───────  Coder: acceptance → unit → code (all pass)
        │
        ▼
  04 Refactoring ──────────  Refactorer: CRAP ≤6, dedup, property tests
        │
        ▼
  05 Hardening ────────────  Architect: language + Gherkin mutation,    [spot-check]
        │                    kill survivors, full suite
        │
        └──── feedback ────► back to Specifier, Coder, Refactorer
```

Each stage is owned by one agent **role** and produces plain files the next stage reads. Early stages are collaborative; later stages are autonomous, gated by machine-checkable criteria.

---

## Quick Start

### Prerequisites

- An ICM-capable AI coding agent (e.g. Claude Code)
- An informal specification to process (notes, a napkin sketch, a paragraph)
- A target project with the test and mutation tooling named during setup

### Setup (one time)

```bash
cd spec-to-code
# In your agent, type:
setup
```

You answer 8 questions about your language, test frameworks, mutation tools, quality thresholds, compute budget, and spot-check rates. This configures the workspace permanently.

### Run the Pipeline

```bash
# Paste your informal spec and type:
intake
```

Then walk the stages. You review the task breakdown (Stage 01), spot-check the Gherkin (Stage 02), and spot-check the final code (Stage 05). Stages 03 and 04 run autonomously, gated by passing tests and metrics.

---

## The Five Stages

### Stage 01 — Intake & Hardening
**In:** informal spec. **Out:** hard spec + numbered tasks. **You:** review the task breakdown and resolve flagged ambiguities. Most human-involved stage.

### Stage 02 — Specification (Specifier)
**In:** tasks. **Out:** pruned Gherkin feature files + coverage map. **You:** spot-check scenarios for fidelity.

### Stage 03 — Implementation (Coder)
**In:** pruned Gherkin. **Out:** acceptance tests → unit tests → code, all green. **You:** nothing — gated by passing tests.

### Stage 04 — Refactoring (Refactorer)
**In:** passing code. **Out:** every method at CRAP ≤6, duplication removed, property tests passing. **You:** nothing — gated by metrics and property tests.

### Stage 05 — Hardening (Architect)
**In:** refactored code + suite. **Out:** zero surviving code mutants, zero surviving Gherkin mutants, full suite green. Hands results back to Stages 02–04. **You:** spot-check the final code.

---

## Roles & Handoffs

One agent plays five roles, one per stage: **Analyst → Specifier → Coder → Refactorer → Architect**. Each does only its own job and hands off through its `output/` folder. The Architect closes the single feedback loop, routing survivors back to the role best able to fix them. See `shared/agent-roles.md`.

---

## Quality Gates

| Stage | Gate |
|-------|------|
| 03 | 100% of acceptance + unit tests pass |
| 04 | CRAP ≤ 6 per method, duplication removed, property tests pass |
| 05 | Coverage threshold met, zero surviving code/Gherkin mutants, full suite passes |

Thresholds and the mutation compute budget live in `_config/quality-gates.md`.

---

## Why Human Interaction Decreases

Each stage converts a softer artifact into a harder one and adds machine-checkable guarantees — concrete spec, executable scenarios, passing tests, bounded structure, mutation-proven suite. By the end, machine gates have replaced most of the judgment needed at intake. The human's remaining job is to confirm, not construct. See `_config/human-interaction-policy.md`.

---

## The Limiting Factor: Compute

Mutation testing in Stage 05 is CPU intensive and is the pipeline's bottleneck — raw computer power, not human time, gates throughput. The workspace controls cost with mutation scope, parallelism, and run cadence (`_config/quality-gates.md`), and every other stage is designed to reduce the number of mutants the Architect must chase (pruned Gherkin, low complexity, strong property tests).

---

## Folder Structure

See `CLAUDE.md` for the full annotated folder map and `CONTEXT.md` for task routing.

---

## Built With

This workspace follows the [Interpretable Context Methodology (ICM)](https://github.com/RinDig/Model-Workspace-Protocol-MWP-) by Jake Van Clief — a method for orchestrating AI agent workflows using folder structure instead of framework code. Numbered folders are stages; markdown files carry the prompts and context; one agent reads the right files at the right moment.

---

## License

MIT
