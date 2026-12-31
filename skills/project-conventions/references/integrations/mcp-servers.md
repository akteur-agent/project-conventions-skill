# MCP servers

Read when implementing or operating a Model Context Protocol (MCP) server. For API contract design see [engineering/api-and-contracts.md](../engineering/api-and-contracts.md); for security see [application/security.md](../application/security.md).

## Transport and deployment

- Choose transport based on supported clients and deployment. Do not implement both local stdio and remote HTTP unless both are needed.
- For local stdio servers, keep protocol output on stdout and send diagnostics to stderr. Document executable/runtime requirements and configuration.
- For network-exposed servers, define authentication, authorization, TLS termination, session behavior, origin/access policy where applicable, and deployment boundaries. Do not expose a development server publicly by default.
- Follow the current MCP specification and maintained SDK behavior; verify transport and security requirements against the actual version in use.

## Tool design and authorization

- Design tools around coherent user tasks, permissions, and safe composition. Avoid exposing unnecessary low-level operations or redundant tools.
- Define input schemas with bounds and validation. Treat tool arguments and server responses as untrusted; enforce authorization and business rules at the server boundary.
- Separate read and write capabilities where that improves clarity. Use protocol annotations such as read-only or destructive hints as advisory metadata only; clients may ignore them and they do not enforce approval.
- Require explicit approval or policy checks for consequential mutations when appropriate. Hiding tools in a read-only mode is not a substitute for server-side authorization.
- Keep output concise, bounded, paginated where needed, and limited to authorized fields. Avoid returning secrets or unrelated personal data.

## Reliability and safety

- Define idempotency and retry behavior for writes. Handle timeouts and partial completion without duplicating operations.
- Log protocol and operational errors without credentials, session secrets, or unnecessary user content.
- Test malformed input, denied authorization, oversized results, connection failure, cancellation, and repeated requests in an authorized environment.
- Document capabilities, configuration, permissions, data handling, and known limitations. For consequential tools, make the effect and target clear before execution.
