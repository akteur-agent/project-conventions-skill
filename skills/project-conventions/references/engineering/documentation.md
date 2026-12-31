# Documentation

Read when creating or updating setup, usage, API, configuration, architecture, operations, or contribution documentation.

## Write for the reader and task

- Identify the intended reader and the task they need to complete. Separate tutorials, task-oriented how-to guides, reference material, and conceptual explanations when the project has enough documentation to benefit.
- Put prerequisites, supported versions, and the shortest working setup path near the beginning of getting-started material.
- Use precise, runnable examples. Clearly mark placeholders, required permissions, side effects, and environment assumptions. Do not use real secrets or personal data in examples.
- Document errors and recovery steps where users or operators need them. Explain what a command changes before suggesting destructive or publishing operations.

## Keep docs accurate

- Update documentation when behavior, installation, configuration, public contracts, data lifecycle, security controls, support policy, or operations change.
- Keep examples, screenshots, generated API docs, schemas, and configuration samples aligned with source. Regenerate generated documentation from its source where applicable.
- Label assumptions, version-specific behavior, and limitations. Avoid presenting temporary workarounds as permanent guarantees.
- Prefer links to authoritative project sources and keep relative links valid after reorganizing docs.

## Documentation scope

- Use the repository's existing documentation system and style. A README may be enough for a small project; larger systems may need focused guides or a docs site.
- Avoid duplicating the same rule in multiple documents. Choose one source of truth and link to it.
- Keep internal architecture and operational details out of public docs when they expose confidential information; provide safe public equivalents where needed.
