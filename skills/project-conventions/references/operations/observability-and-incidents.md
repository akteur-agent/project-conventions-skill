# Observability and incidents

Read when adding logs, metrics, traces, health checks, alerts, or incident procedures.

## Signals and diagnostics

- Collect only signals needed to operate and improve the service. Follow privacy, security, and retention policies; avoid secrets and unnecessary personal data.
- Use structured, correlated events where useful. Avoid high-cardinality or sensitive labels that create cost or privacy problems.
- Distinguish liveness (process can continue) from readiness (safe to receive traffic) when the platform uses both. Health checks should be cheap and reflect dependencies appropriately.
- Make operator errors actionable while keeping user-facing errors appropriately concise and safe.

## Alerts and incidents

- Alert on user-impacting symptoms with actionable thresholds, ownership, and escalation paths. Tune for signal rather than every transient failure.
- Document how to investigate, mitigate, communicate, and recover from common incidents. Align incident procedures with organizational policy.
- Define service objectives and error budgets only when they help guide reliability decisions and can be measured.
- After significant incidents, preserve a blameless timeline, impact, contributing factors, and specific follow-ups with owners when the team practices post-incident reviews.

## Data and cost

- Define access, retention, and deletion for operational records. Restrict sensitive logs and test redaction behavior.
- Estimate storage and query costs at expected volume. Sample or aggregate high-volume signals where appropriate without losing required security/diagnostic detail.
- Treat monitoring integrations, webhooks, and alert destinations as external credentialed systems. Protect credentials and avoid sensitive notification payloads.
