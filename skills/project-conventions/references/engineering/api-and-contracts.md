# APIs and contracts

Read when designing or changing an API, CLI, plugin interface, event schema, or other interface consumed outside its implementation.

## Identify consumers and ownership

- Identify consumers, owners, trust boundaries, lifecycle, and whether the interface is public, internal, generated, or experimental.
- Treat documented behavior and widely relied-upon behavior as contracts. Search callers, examples, tests, generated clients, schemas, and downstream repositories where accessible.
- Avoid exposing internal implementation details as stable public contracts without a reason.

## Design interfaces

- Make names, types, defaults, validation, errors, authorization, pagination, idempotency, and retry behavior explicit where relevant.
- Prefer consistent conventions across related operations. Keep responses bounded and avoid returning unnecessary sensitive data.
- Separate authentication from authorization. Enforce permissions at trusted service boundaries, not only in clients or UI controls.
- Use established interface-description formats such as OpenAPI, protobuf, JSON Schema, or language-native types when they improve interoperability and validation. Do not add a schema system without consumers or maintenance value.
- Generate clients from a canonical contract when multiple clients need synchronized types; review generated output and avoid editing generated clients manually.

## Change management

- For contract changes, assess impact on all known producers and consumers. Prefer additive changes when practical and coordinate rollout for breaking changes.
- Define error semantics and compatibility expectations. Include examples and migration notes for user-visible changes.
- Add contract tests or consumer-driven checks where they materially reduce drift. See [compatibility-and-migrations.md](compatibility-and-migrations.md).
