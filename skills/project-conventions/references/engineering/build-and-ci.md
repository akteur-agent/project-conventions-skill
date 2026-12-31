# Build and CI

Read when adding or changing build automation, CI workflows, quality gates, or artifact generation.

## Build design

- Use the project's supported build system and keep the default build reproducible from tracked inputs.
- Make build steps explicit, fail on errors, and avoid hidden dependence on developer machine state, network services, or mutable external tools.
- Separate source generation, compilation, testing, packaging, and publishing so failures and permissions are understandable.
- Cache only data that can be safely regenerated. Ensure cache keys include relevant toolchain and dependency inputs; do not treat caches as an authoritative artifact store.

## CI workflow

- Trigger checks for the repository's actual branch and review model. Avoid redundant or unexpectedly expensive duplicate runs.
- Run relevant formatting, lint, type, test, security, and build checks according to project risk and available tooling. Keep checks actionable and document required local equivalents.
- Use least-privilege job permissions. Give write permissions only to jobs that need them, protect deployment environments, and do not expose secrets to untrusted pull-request code.
- Pin or control third-party actions and reusable workflows according to the supply-chain policy. Review action upgrades as code changes.
- Do not let CI publish, deploy, or mutate production merely because a test job passed. Separate validation from privileged release/deployment and require the configured approval gates.

## Artifacts and generated files

- Identify whether artifacts are committed, attached to a release, published to a package registry, or deployed. Avoid publishing debug symbols, secrets, local config, or unintended files.
- Generate derived code and documentation from tracked source/schema when appropriate. Verify outputs are deterministic and review diffs after regeneration.
- Define artifact retention, provenance, signatures, and checksums based on distribution and threat model rather than adding them without a consumer need.

## Maintenance

- Keep CI runtimes and actions supported. Update them through reviewed changes and test workflow behavior, not only YAML syntax.
- Make flaky tests, skipped jobs, and temporary exceptions visible with owners and revisit conditions. Do not hide failures by weakening gates without an explicit decision.
