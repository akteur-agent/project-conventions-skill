# Security

Read when an application handles accounts, network requests, untrusted input, sensitive data, secrets, or privileged operations. For dependency and CI risks see [engineering/dependencies-and-supply-chain.md](../engineering/dependencies-and-supply-chain.md); for privacy and retention see [data-and-privacy.md](data-and-privacy.md).

## Threats and trust boundaries

- Identify assets, actors, trust boundaries, and likely abuse cases in proportion to the system's risk. Revisit the model when architecture or data flows change.
- Enforce authentication and authorization at trusted server or service boundaries. UI hiding, client checks, protocol hints, and obscurity are not access controls.
- Apply least privilege to users, services, bots, CI jobs, and credentials. Separate development and production identities where feasible.

## Input, output, and web protections

- Validate untrusted input at the boundary, impose resource limits, use parameterized database operations, and encode output for its destination.
- Protect state-changing browser flows from request forgery and other relevant web threats. Use framework protections rather than custom security primitives.
- Configure security headers to fit the framework and deployment. Use restrictive Content Security Policy where feasible; enable HSTS only for correctly configured HTTPS domains, understanding subdomain and preload consequences.
- Rate-limit endpoints vulnerable to credential attacks, abuse, or resource exhaustion, tuning for the use case and legitimate clients.

## Authentication, tokens, and secrets

- When managing passwords, use maintained authentication components and current password-hashing recommendations (commonly Argon2id). Tune parameters for the deployment; delegate to a reputable identity provider when appropriate.
- Generate tokens with a cryptographically secure random source. Show secrets only as needed and store verification hashes instead of recoverable tokens when possible.
- Protect secrets that must be read again with an appropriate secret manager or encryption design. Keep key material separate from ciphertext, define rotation and access, and document recovery implications.
- Bootstrap initial administrators safely; do not leave an unauthenticated claim path available after initialization.
- Never place credentials in source control, logs, URLs, test fixtures, or client bundles. Rotate exposed credentials; deleting them from the current tree is not remediation by itself.

## Cryptography and transport

- Use maintained cryptographic libraries and established protocols. Do not design cryptographic primitives or protocols from scratch.
- Select algorithms, modes, key sizes, nonce handling, and key management based on current standards and the threat model. A key length alone does not make a system quantum-proof.
- Assess post-quantum migration based on data lifetime, protocol support, interoperability, and current standards. Verify actual client, library, and TLS-termination support.
- Identify where TLS terminates and ensure traffic is protected across all relevant hops. Do not assume a particular proxy or cipher configuration.

## Security testing and disclosure

- Test only in authorized local, staging, or dedicated environments with agreed scope. Never probe third-party or production systems without explicit authorization.
- Cover relevant authorization boundaries, malformed input, injection, cross-site scripting, request forgery, path traversal, rate limits, session/token expiry, resource exhaustion, and secret leakage.
- Add regression coverage for fixed security defects where feasible. Follow coordinated vulnerability disclosure and share exploit details only with appropriate audiences and timing.
