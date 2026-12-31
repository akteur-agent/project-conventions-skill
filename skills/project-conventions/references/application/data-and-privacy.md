# Data and privacy

Read when a project collects, stores, transforms, exports, shares, or deletes user or operational data. For cryptographic and access controls see [security.md](security.md); for database changes see [engineering/compatibility-and-migrations.md](../engineering/compatibility-and-migrations.md).

## Minimize and classify

- Collect and retain only data needed for a defined product, legal, security, or operational purpose. Classify sensitive data and identify where it flows, including logs, analytics, backups, caches, and third-party processors.
- Explain collection, use, sharing, and retention to users as required by product policy and applicable law. Do not infer legal compliance from a generated privacy notice.
- Separate product analytics, operational telemetry, security audit records, and user content; they have different purposes, access needs, and retention rules.

## Data lifecycle

- Define retention and deletion behavior for primary storage, replicas, indexes, caches, exports, backups, and third-party systems. State limitations and timing honestly.
- Provide export in useful, documented formats when users need portability. Include enough schema and metadata to make exports understandable while excluding secrets and data the user is not authorized to access.
- Choose storage and history mechanisms based on data model, concurrency, durability, recovery needs, and operational skills. Avoid keeping indefinite history or trash without an explicit need and retention policy.
- Test deletion, export, backup, restore, and migration behavior with representative data and permissions.

## Telemetry and external processors

- Decide explicitly whether analytics or telemetry are appropriate. Minimize fields, disclose destinations and purpose, and provide consent or controls where policy or law requires.
- Review data sent to analytics, error-reporting, AI, email, payment, and other third-party services. Apply data minimization, access control, retention, and processor review appropriate to sensitivity.
- Avoid putting secrets, raw tokens, or unnecessary personal data into URLs, logs, crash reports, or notifications.

## Backups

- Define recovery objectives, frequency, retention, encryption, access, and responsibility for backups according to data value and service needs.
- Use application- or database-aware backup mechanisms for live data. Protect keys separately and test restoration in a controlled environment.
- Backups can conflict with deletion obligations; define how expired or deleted data ages out of backup retention and explain the behavior.
