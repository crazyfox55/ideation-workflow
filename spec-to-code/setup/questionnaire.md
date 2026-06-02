# Onboarding Questionnaire

All questions in a single pass. Answers configure the workspace permanently — they describe the target project and how the pipeline should enforce quality, not the content of any specific task. Run once with the `setup` trigger.

---

## Questions

### Q1: Primary Language & Runtime
What language, runtime version, and package manager does the target project use?

- **Placeholders:** `{{PRIMARY_LANGUAGE}}`, `{{RUNTIME_VERSION}}`, `{{PACKAGE_MANAGER}}`
- **Files:** `shared/tech-stack.md`
- **Type:** free text
- **Example:** "Python, 3.12, uv"

### Q2: Test Frameworks
Which frameworks run acceptance (Gherkin), unit, and property-based tests?

- **Placeholders:** `{{BDD_FRAMEWORK}}`, `{{UNIT_FRAMEWORK}}`, `{{PROPERTY_FRAMEWORK}}`
- **Files:** `shared/tech-stack.md`
- **Type:** free text
- **Example:** "behave, pytest, hypothesis"

### Q3: Mutation Tooling
Which tools perform source-code mutation and Gherkin/spec mutation?

- **Placeholders:** `{{CODE_MUTATION_TOOL}}`, `{{GHERKIN_MUTATION_TOOL}}`
- **Files:** `shared/tech-stack.md`
- **Type:** free text
- **Example:** "mutmut for code; a scenario-perturbation script for Gherkin"

### Q4: Quality Tooling
Which tools report coverage, complexity/CRAP, and duplication?

- **Placeholders:** `{{COVERAGE_TOOL}}`, `{{COMPLEXITY_TOOL}}`, `{{DUPLICATION_TOOL}}`
- **Files:** `shared/tech-stack.md`
- **Type:** free text

### Q5: Commands
Provide the exact commands for install, each test layer, the full suite, mutation runs, coverage, and complexity.

- **Placeholders:** `{{INSTALL_COMMAND}}`, `{{ACCEPTANCE_COMMAND}}`, `{{UNIT_COMMAND}}`, `{{PROPERTY_COMMAND}}`, `{{FULL_SUITE_COMMAND}}`, `{{CODE_MUTATION_COMMAND}}`, `{{GHERKIN_MUTATION_COMMAND}}`, `{{COVERAGE_COMMAND}}`, `{{COMPLEXITY_COMMAND}}`
- **Files:** `shared/tech-stack.md`
- **Type:** free text

### Q6: Quality Thresholds
What are the gate thresholds? CRAP defaults to 6. Provide coverage target, duplication limit, and mutation kill expectation.

- **Placeholders:** `{{COVERAGE_THRESHOLD}}`, `{{DUPLICATION_THRESHOLD}}`
- **Files:** `_config/quality-gates.md`
- **Type:** free text
- **Note:** CRAP ≤ 6 and zero surviving mutants are fixed defaults; only override with explicit rationale.

### Q7: Compute Budget for Mutation
How should mutation cost be controlled? Provide scope, parallelism, and full-run cadence.

- **Placeholders:** `{{MUTATION_SCOPE}}`, `{{MUTATION_PARALLELISM}}`, `{{FULL_MUTATION_CADENCE}}`
- **Files:** `_config/quality-gates.md`
- **Type:** free text
- **Example:** "changed modules only; 8 workers; full run nightly"

### Q8: Human Spot-Check Rates
What fraction of Gherkin scenarios (Stage 02) and changed files (Stage 05) should the human spot-check?

- **Placeholders:** `{{GHERKIN_SPOTCHECK_RATE}}`, `{{CODE_SPOTCHECK_RATE}}`
- **Files:** `_config/human-interaction-policy.md`
- **Type:** free text
- **Example:** "20% of scenarios; 25% of changed files"

---

## Post-Onboarding Process

1. **Pass 1:** Replace all direct placeholders in their target files.
2. **Scan:** Check every `.md` file for remaining `{{` patterns — resolve any that remain.
3. **Confirm:** Tell the user: "Your spec-to-code workspace is configured for {{PRIMARY_LANGUAGE}}. To process a specification, paste your informal spec and say `intake`."
