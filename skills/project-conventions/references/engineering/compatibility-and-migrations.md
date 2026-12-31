# Compatibility and migrations

Read when changing a public interface, persisted data, configuration, file format, CLI behavior, or an upgrade path. For API contract design, also read [api-and-contracts.md](api-and-contracts.md).

## Identify contracts and consumers

- Identify who or what consumes the interface: users, other services, scripts, plugins, stored files, databases, or supported older clients.
- Treat documented behavior as a contract even when it is not enforced by a formal schema. Check the implementation, tests, examples, generated clients, and downstream callers for additional consumers.
- Keep API, CLI, configuration, and file-format changes consistent across producers and consumers. Use schema or contract tests where they provide meaningful protection.

## Plan breaking changes

- Prefer additive, backward-compatible changes when practical. If breaking behavior is necessary, state who is affected, why, and what migration is available.
- For supported interfaces, define a deprecation period and removal point appropriate to the release cycle and user impact. Do not promise indefinite compatibility.
- Security, privacy, data-integrity, and legal requirements can justify faster removal. Explain the risk and provide the safest feasible migration or mitigation.
- Version public schemas or protocols when consumers need to negotiate compatibility. Avoid versioning every internal interface without a need.

## Data and configuration migrations

- Make migrations deterministic, repeatable where possible, and safe to recover from. Define behavior for partial failure, concurrent application instances, interrupted runs, and rollback or forward repair.
- Back up irreplaceable data before a risky migration and test restoration. A backup does not make an unsafe migration safe unless restore has been verified.
- Consider expand-and-contract sequencing for rolling deployments: deploy readers/writers compatible with old and new shapes, migrate data, then remove the old shape in a later step.
- Preserve user configuration and unknown fields when feasible. Document renamed, removed, or reinterpreted settings, defaults, and precedence.
- Test migrations with representative old-version data, empty data, boundary cases, and realistic volume where scale matters. Avoid running destructive migration tests against production data.

## Release and rollback

- Coordinate client and server rollout order when versions must interoperate. Document the supported compatibility window and minimum versions when users need to know it.
- Define whether rollback is supported after a schema or format migration. If rollback cannot safely reverse data changes, document the forward-recovery plan and prevent deploying an incompatible old binary silently.
- Include user-visible compatibility changes and required actions in release notes. Keep examples and generated clients aligned with the new contract.
