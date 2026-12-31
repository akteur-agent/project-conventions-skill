# Architecture and design

Read when making structural, cross-cutting, or long-lived technical choices.

## Choose proportionate architecture

- Start from user and system requirements, quality attributes, constraints, and expected change patterns. Prefer the simplest design that meets them without foreclosing likely needs.
- Inspect existing architecture and conventions. Reuse established patterns unless there is evidence they prevent the requested outcome or create unacceptable risk.
- Make boundaries explicit around ownership, data, failure, and security. Keep dependencies flowing in a direction that is understandable and testable; avoid cycles and unnecessary shared mutable state.
- Consider operability, upgrade paths, observability, performance, accessibility, deployment, and team expertise alongside implementation elegance.
- Do not introduce services, frameworks, abstraction layers, databases, queues, or code generation solely for speculative future scale.

## Evaluate alternatives

For meaningful decisions, compare realistic options against requirements, costs, failure modes, security/privacy, migration effort, and reversibility. Distinguish verified constraints from assumptions and unknowns.

## Record consequential decisions

Use the repository's existing ADR or decision-record format when a choice has long-term impact or is difficult to reverse. Keep it concise and record:

- Context and problem.
- Decision and status.
- Alternatives considered and why they were not chosen.
- Consequences, risks, and follow-up/revisit conditions.

Do not create a decision record for routine implementation details. Update or supersede an existing record when the decision changes rather than leaving contradictory guidance.
