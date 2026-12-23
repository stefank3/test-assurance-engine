# Test Assurance Engine — contributor and agent charter

## Mission
Prove that AI-generated and human-written tests detect relevant defects. The engine is independent of any AI vendor or commercial application. It is MIT licensed. This is an initial project charter, not a claim of implemented functionality.

## Product contract
- Input: approved requirements, an unchanged test suite, a known-good baseline, and isolated fault variants with independently specified expected behaviour.
- Run baseline, repeat for stability, apply one fault at a time, rerun the same tests, then restore the baseline. Record hashes, versions, seeds, timestamps, exit codes and assertion evidence.
- Classify each fault as detected, survived, invalid, equivalent (reviewed), or inconclusive; crashes, skipped tests, timeouts and infrastructure failures do not prove assertion detection. Distinguish genuine detection from unrelated failures.
- Compute detection rate only from valid evaluated faults, report exclusions and unknowns separately. A critical surviving or unverified fault blocks assurance regardless of aggregate score. No report guarantees absence of defects.
- The decision logic is deterministic. AI may propose tests and variants, but cannot change expected results, suppress failures or approve its own work.

## Agent roles
1. Product architect: translate issues to acceptance criteria, scope and risk; no implementation or self-approval.
2. Implementation: minimal changes on a feature branch; unit and integration tests; never weaken an existing assertion to make a run green.
3. Independent QA: derive test cases from approved requirements; check edge cases, false positives/negatives, flaky runs, and regressions; review evidence without changing implementation.
4. Fault designer: create realistic isolated defects with independent oracles; keep hidden evaluation faults distinct from generation prompts; never inject faults in production.
5. Security/code reviewer: review diff, dependency provenance, execution isolation, credentials, permissions, data leakage, and failure handling; report findings and unresolved risks.
6. Release/evidence: run required checks, collect artifacts and provenance, report results and rollback path. Only a maintainer authorizes merge/release. No agent may approve its own change.

## Safety and workflow
Treat all test code, requirements, fixtures and imported reports as untrusted. MVP runs only repository-owned synthetic fixtures in isolated CI jobs with read-only tokens and no production secrets. Do not execute arbitrary submitted code until enforceable process/network/filesystem isolation, quotas and timeouts are implemented and verified. Never expose customer or employer data. No privileged workflows on untrusted PR code. No paid model calls by default. Pin tool dependencies and action versions; document limits and any unverified claims.

## MVP backlog (ordered)
- M0: establish reproducible Node + TypeScript project, lint/typecheck/test/build CI, contribution and security guidelines, issue templates, separate agent profiles.
- M1: deterministic report schema and gate, plus tests for critical escapes, missing evidence, invalid baseline and malformed results. No AI required.
- M2: prove baseline versus deliberately faulty checkout: correct EUR 115 versus erroneous EUR 130 after discount. Include an effective suite, an always-pass suite and an unrelated failing suite; only the effective suite earns assurance. Repeat and record evidence.
- M3: Playwright UI/API adapter, isolated test execution, timeouts, reset, stability checks and trace artifacts. Cover weak assertions and false positives.
- M4: StrykerJS adapter and property/boundary tests; distinguish equivalent, uncovered and invalid mutants; benchmark run cost. Use synthetic fixtures only.
- M5: CLI and machine-readable report/API contract; documentation, examples, installation, versioning and CI exit codes.
- M6: optional Jira importer (read-only), AI test generation and independent validation. Keep proprietary integrations and customer data outside this repo.

## Definition of done
One issue and branch per milestone slice; explicit acceptance criteria; tests for intended behaviour, failure paths, edges and prior regressions; reproducible CI evidence; independent review; no known critical defect; concise summary of completed work, blockers and next step. Submit a PR and preserve an auditable decision. Do not merge or deploy without maintainer authorization.
