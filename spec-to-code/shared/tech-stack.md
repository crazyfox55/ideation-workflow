# Tech Stack & Tooling

Configured once during setup. Every stage from 02 onward reads this file to know which language, frameworks, and tools to target. Placeholders are filled in by the onboarding questionnaire.

## Language & Runtime

- **Primary language:** {{PRIMARY_LANGUAGE}}
- **Runtime / version:** {{RUNTIME_VERSION}}
- **Package manager:** {{PACKAGE_MANAGER}}

## Test Frameworks

| Layer | Tool | Notes |
|-------|------|-------|
| Acceptance (Gherkin) | {{BDD_FRAMEWORK}} | Executes feature files from Stage 02 |
| Unit | {{UNIT_FRAMEWORK}} | Fast, isolated tests |
| Property-based | {{PROPERTY_FRAMEWORK}} | Used in Stage 04 |

## Mutation Tooling

| Target | Tool | Notes |
|--------|------|-------|
| Source-code mutation | {{CODE_MUTATION_TOOL}} | Stage 05 — CPU intensive |
| Gherkin / spec mutation | {{GHERKIN_MUTATION_TOOL}} | Stage 05 |

## Quality Metrics

| Metric | Tool |
|--------|------|
| Coverage | {{COVERAGE_TOOL}} |
| CRAP / cyclomatic complexity | {{COMPLEXITY_TOOL}} |
| Duplication | {{DUPLICATION_TOOL}} |

## Commands

| Action | Command |
|--------|---------|
| Install dependencies | `{{INSTALL_COMMAND}}` |
| Run acceptance tests | `{{ACCEPTANCE_COMMAND}}` |
| Run unit tests | `{{UNIT_COMMAND}}` |
| Run property tests | `{{PROPERTY_COMMAND}}` |
| Run full test suite | `{{FULL_SUITE_COMMAND}}` |
| Run code mutation | `{{CODE_MUTATION_COMMAND}}` |
| Run Gherkin mutation | `{{GHERKIN_MUTATION_COMMAND}}` |
| Coverage report | `{{COVERAGE_COMMAND}}` |
| Complexity / CRAP report | `{{COMPLEXITY_COMMAND}}` |

Only run commands that exist in the target project. If a command is missing, record it in the stage output rather than inventing a substitute.
