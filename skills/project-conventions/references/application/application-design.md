# Application design

Read when designing or changing application architecture, configuration, error behavior, or runtime behavior. For APIs see [engineering/api-and-contracts.md](../engineering/api-and-contracts.md); for data and privacy see [data-and-privacy.md](data-and-privacy.md); for security see [security.md](security.md).

## Boundaries and behavior

- Avoid duplicating business rules across interfaces. Share logic or expose an API when it simplifies correctness and supports real consumers; not every app needs a separate public API.
- Choose architecture and frameworks from requirements, existing code, team expertise, deployment, and lifecycle. Avoid speculative layers and infrastructure.
- Keep configuration sources understandable. Document the source of truth, precedence, defaults, validation, and how operators inspect effective values.
- Preserve unknown settings and user data when configuration is rewritten where practical. Explain destructive migrations and provide a recovery path.

## Errors and diagnostics

- Give users actionable messages appropriate to their context. Do not expose stack traces, secrets, internal paths, or sensitive data in user-facing errors.
- Log enough context to diagnose failures while following project privacy and retention policies. Never log credentials or tokens.
- Make failure behavior explicit for unavailable dependencies, invalid configuration, partial operations, and retries. Avoid retries that can duplicate non-idempotent work.

## Resilience and resource use

- Define timeouts, cancellation, retry limits, and backoff for remote or long-running operations where applicable.
- Bound resource use for user-controlled or potentially large work: input size, concurrency, memory, execution time, and result size.
- Degrade gracefully only where doing so preserves correctness and user understanding. Do not silently drop writes or return stale data as current.
- Measure performance against representative workloads before optimizing. Keep user-visible reliability and features ahead of arbitrary benchmark scores.
