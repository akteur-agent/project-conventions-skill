# Testing and quality

Read when adding behavior, fixing defects, changing interfaces, or establishing a project's quality checks.

## Test strategy

- Choose test levels based on architecture, risk, feedback speed, and failure cost. Unit, integration, contract, end-to-end, property-based, fuzz, and manual tests serve different purposes.
- Test observable behavior and important invariants. Avoid tests coupled only to implementation details unless those details are the contract.
- Add regression coverage for reproducible defects when practical. Include failure paths, boundaries, permissions, and data-integrity cases proportional to risk.
- Use deterministic, synthetic fixtures. Make external services explicit; use fakes, sandboxes, or test accounts rather than production data or credentials.
- Keep tests isolated and repeatable. Clean up resources and avoid order-dependent tests, shared mutable fixtures, or reliance on wall-clock/network behavior without controls.

## Quality checks

- Use the repository's existing formatter, linter, type checker, static analysis, and build checks. For new projects, choose a small set that catches meaningful defects and can run locally or in CI.
- Make CI checks relevant, deterministic, and actionable. Avoid gates based solely on arbitrary coverage percentages or noisy performance measurements.
- Treat skipped tests and flaky tests as visible debt. Do not silently weaken or delete a failing test merely to get a green run; understand whether the test or implementation is wrong.
- Review the final change and test diff. Ensure tests do not contain real personal information, secrets, or unintended network access.

## Security and quality-sensitive paths

- Test security behavior only in authorized local, staging, or dedicated environments with agreed scope. See [security.md](../application/security.md).
- Prioritize deeper tests for authentication, authorization, payments, migrations, data deletion, cryptographic boundaries, and other high-impact paths.
- Use accessibility, performance, and reliability checks that match user requirements and can be measured consistently.
