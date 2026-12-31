# Deployment and hosting

Read when deploying, hosting, backing up, or changing production infrastructure. For container-specific practices see [containers.md](containers.md); for service signals and incidents see [observability-and-incidents.md](observability-and-incidents.md).

## Deployment process

- Inspect the project's hosting platform, deployment workflow, environment configuration, and rollback process. Do not assume a VPS, cloud vendor, proxy, or service manager.
- Treat production deployments, infrastructure changes, credential changes, and data migrations as consequential. Follow repository/organization approvals and obtain required user authorization.
- Verify target environment, artifact/version, configuration, permissions, and expected impact before deploying. Prefer preview or plan modes where available.
- Define health/verification signals, rollout strategy, and rollback or forward-recovery steps. A successful build does not alone prove a safe deployment.
- Keep development, staging, and production credentials and data isolated. Use approved secret stores and short-lived credentials where supported.

## Backups and recovery

- Set backup frequency, retention, destination, encryption, access, and recovery objectives based on data value, sensitivity, and operational requirements.
- Exclude credentials and unnecessary personal data. Keep encryption keys separate and document recovery access.
- Use database-aware mechanisms for live data. Test restoration in a controlled environment and repeat at a cadence proportionate to data-loss risk.
- Define how deletion and retention policies interact with backups, replicas, archives, and exported copies.

## Infrastructure hygiene

- Keep infrastructure configuration reviewed and reproducible. Preview destructive changes and inspect state/plan before applying.
- Avoid exposing admin interfaces or data services publicly without an explicit requirement and appropriate authentication, network controls, and monitoring.
- Document operator-owned settings and platform limits without committing confidential hostnames, addresses, or credentials to public repositories.
