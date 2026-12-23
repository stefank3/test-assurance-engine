# Test Assurance Engine

**A passing test is not proof that it can catch a bug.**

An open-source, framework-agnostic project for measuring the effectiveness of developer-written and AI-generated tests across the Software Testing Life Cycle (STLC), using controlled defects and reproducible evidence.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
**Status:** Early development · Design charter approved · No installable release yet

## The problem

AI can generate thousands of plausible tests. But an execution report showing "all green" cannot tell us whether those tests would catch a broken business rule. High coverage is not the same thing as effective assertions.

Test Assurance Engine aims to measure what a test suite actually detects, without requiring an AI model to grade its own output.

## How it will work

```mermaid
flowchart LR
    A[Approved requirements] --> B[Unchanged test suite]
    B --> C[Baseline and isolated faults]
    C --> D[Evidence and escaped defects]
    D --> E[Deterministic quality gate]
```

1. Agree on the requirement, expected behaviour and critical risks.
2. Run the unchanged test suite against a known-good baseline; repeat to check stability.
3. Apply controlled defects to isolated, synthetic application variants, one at a time.
4. Run the same tests against each variant; identify expected assertion failures, surviving defects and inconclusive runs.
5. Produce a machine-readable report with reproducible evidence and a deterministic quality gate.

## Example: a discount that disappears at checkout

A checkout is meant to charge EUR 115 after a discount. Consider a deliberately broken variant that charges EUR 130.

| Suite | Correct baseline | Broken checkout | Assurance |
| --- | --- | --- | --- |
| Checks the actual total | Pass | Fails on the total assertion | Detects defect |
| Checks only that the checkout page opens | Pass | Pass | Defect survives |
| Fails before reaching checkout | Fail | Fail | Inconclusive |

This is an illustrative planned acceptance scenario, not a published engine result. An escaped critical defect must block the quality gate. A crash, timeout or unrelated failure is not sufficient evidence that a test detected the intended defect.

## STLC coverage: requirements to closure

The engine is intended to support the full Software Testing Life Cycle, not to replace the QA team.

| STLC phase | Planned capability and gate |
| --- | --- |
| Requirements analysis | Review requirements, detect ambiguity and establish independent expected outcomes and risk. Unclear requirements remain unverified. |
| Test planning | Define scope, test levels, priorities, environment and data needs, entry/exit criteria. |
| Test case design | Evaluate requirement traceability, positive/negative, boundary, equivalence, state-transition and exploratory coverage; identify weak assertions. |
| Environment setup | Verify isolation, baseline health, reproducibility and sanitized data. No production mutation. |
| Test execution | Run existing or generated tests against baseline and isolated faults; capture evidence, detect flaky and invalid runs. |
| Defect management and retesting | Classify escapes, propose improvements, retain reproducible evidence and verify fixes/regression coverage. |
| Test closure | Report coverage gaps, detected/surviving/unknown faults, residual risks and deterministic gates for human release review. |

## Planned test scope

The long-term goal is broad adapter-based coverage, not a claim of support for every framework at launch.

- **Functional:** unit, component, integration, API, contract, database, system, end-to-end, UI, mobile, smoke, sanity, regression and acceptance tests.
- **Non-functional:** accessibility, visual regression, compatibility, security verification on authorized synthetic targets, reliability/recovery, isolated response-time checks, and LLM output evaluation (later).
- **Design techniques:** boundary-value analysis, equivalence partitions, decision tables, state transitions, property-based testing, mutation testing and controlled business-rule fault injection.
- **Manual/exploratory:** review design and traceability and ingest human execution evidence; never claim automated defect detection without executable proof.

**Out of scope:** load and stress testing. The engine will not generate traffic to benchmark capacity or overload systems. It validates test strength rather than replacing performance tools or performing penetration tests.

## Planned capabilities

- **Test assurance:** requirement traceability, assertions, boundary cases, stability and false-positive detection.
- **Fault injection:** isolated business-rule regressions, invalid API responses and authorization/validation failures.
- **Mutation testing:** integration with established tools such as [StrykerJS](https://stryker-mutator.io/), complementing application-level faults.
- **Reproducible reporting:** evidence, run metadata, detection rate, surviving faults, exclusions and deterministic gates.
- **CI integration:** a vendor-neutral CLI and report format suited to pull-request checks.

The initial implementation targets TypeScript unit-test suites and Playwright UI/API automation. A shared evidence schema and adapter contract will allow additional languages, frameworks, test types and report formats without changing the core gate. The validator must work without AI, paid APIs or proprietary services.

## Roadmap

| Milestone | Scope | Status |
| --- | --- | --- |
| Charter | Mission, constraints, agent responsibilities and acceptance criteria | Complete |
| M0 | TypeScript project, tests, CI and contributor/agent setup | Planned |
| M1 | Deterministic report and quality gate; common STLC evidence model | Planned |
| M2 | Known-good/faulty checkout proof and ineffective-suite comparison | Planned |
| M3 | Playwright UI/API and unit-test adapters with evidence | Planned |
| M4 | Mutation testing and boundary/property-based validation | Planned |
| M5 | CLI, JSON report, documentation and first release | Planned |
| M6 | Optional Jira/AI integration and STLC traceability | Planned |
| M7 | Additional test-type/language adapters, risk and closure evidence | Planned |

See [AGENTS.md](AGENTS.md) for the technical charter and working agreements. Track development in [Issues](https://github.com/stefank3/test-assurance-engine/issues) and [Pull Requests](https://github.com/stefank3/test-assurance-engine/pulls).

## Contributing

QA engineers, test automation developers and anyone interested in reliable AI-assisted testing are welcome. Start by opening an issue describing a test-quality problem, synthetic fault scenario or reproducible defect. Small focused pull requests with acceptance criteria and tests are preferred. Do not include employer code, confidential data or credentials.

The project uses independent implementation and QA/review roles; generated tests must not be approved solely by the agent that created them. Maintainer approval is required to merge changes.

## Safety and limitations

This project validates only authorized test targets. Early versions will use synthetic fixtures with no production credentials or customer data. Arbitrary test execution requires verified isolation and resource limits before it is supported. A high detection rate applies only to the faults evaluated; it is not a guarantee of software quality or absence of defects.

## License

[MIT](LICENSE). Open for personal, educational and commercial use under the license terms.
