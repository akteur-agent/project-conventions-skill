# Discord bots

Read when building or maintaining a Discord bot. For general security practices, read [application/security.md](../application/security.md); for agent protocol servers, read [mcp-servers.md](mcp-servers.md).

## Platform design

- Choose the language and maintained Discord library that fit the existing project and supported API version.
- Prefer platform-native interaction patterns, such as application/slash commands, where they suit users and platform policy. Respect rate limits and interaction response deadlines.
- Request only the intents, scopes, and permissions required for the bot's features. Explain privileged intents and obtain required approval/configuration.
- Validate interaction inputs and authorize every sensitive action server-side. A command's visibility or role gating in the UI is not the only permission check.

## Data and credentials

- Store the minimum message, user, and guild data needed. Define purpose, retention, deletion, and access before persisting message content or identifiers.
- Keep bot tokens in approved secret storage. Do not commit them, include them in logs, or expose them to client-side code.
- Use separate development credentials or a test application when available. Keep development and production guilds/permissions isolated.

## Reliability and operations

- Handle rate limits, retries, reconnects, duplicate events, and partial failures deliberately. Use idempotency or event deduplication where repeated delivery could cause side effects.
- Keep responses bounded and avoid leaking private data into public channels. Defer or acknowledge interactions according to platform requirements.
- Monitor failures without logging tokens or unnecessary personal data. Document required permissions, setup, supported commands, and operational recovery.
