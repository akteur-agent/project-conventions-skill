# AI-enabled features

Read when building a product that sends user input to models or uses generated content in application workflows. For general application and data practices, read [application-design.md](application-design.md) and [data-and-privacy.md](data-and-privacy.md).

## Providers and data boundaries

- Choose hosted, local, or user-provided models based on product needs, latency, cost, privacy, licensing, and operational capacity.
- Explain what data is sent to each provider, where it is processed, and how provider retention/training settings work. Do not promise privacy properties that are not verified for the selected provider and configuration.
- Protect API keys and provider credentials using the application's secret-management approach. Never expose server credentials to clients or logs.
- Treat model output and retrieved content as untrusted input. Validate, constrain, and authorize any downstream action independently of the model's text.

## Reliability and user control

- Make uncertainty and limitations visible where they affect decisions. Provide user review for high-impact or irreversible actions.
- Define behavior for timeouts, rate limits, malformed responses, refusals, unavailable models, and provider changes. Avoid silently treating failed generation as valid output.
- If AI is optional, keep setup and disable behavior understandable and preserve useful non-AI paths where feasible. If AI is core, clearly define required setup and failure modes.
- Where use is billed, provide reasonable usage visibility and limits. Do not promise a hard spending cap unless token metering, asynchronous usage, retries, and provider billing semantics support one.

## Evaluation and change management

- Define task-specific quality and safety criteria before choosing models or prompts. Test representative inputs, edge cases, and regressions.
- Track model/provider, prompt, and configuration changes that affect behavior. Re-evaluate when these change materially.
- Keep human approval and deterministic policy checks for consequential tool use, financial actions, access decisions, and data mutations. Model confidence or a generated explanation is not authorization.
