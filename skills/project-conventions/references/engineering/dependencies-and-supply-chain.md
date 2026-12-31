# Dependencies and supply chain

Read when adding, updating, removing, or auditing libraries, tools, build plugins, container base images, or CI actions.

## Choosing dependencies

- Prefer existing platform or project capabilities when they meet the need. Evaluate maintenance activity, security posture, license compatibility, transitive dependencies, supported runtimes, size, and operational cost.
- Use reputable sources and verify package identity to reduce typosquatting and dependency-confusion risk. Follow organization-approved registries and namespaces.
- Add only needed components. Understand install scripts, native code, plugins, and permissions before introducing them into privileged build or runtime paths.
- Record material choices in package manifests and lockfiles using ecosystem tooling. Follow existing version-range and update policies.

## Updates and vulnerabilities

- Keep dependencies and base images on supported versions. Prioritize actively exploited vulnerabilities, reachable vulnerable code, and high-impact advisories while accounting for compatibility and deployment risk.
- Review changelogs and breaking changes for major updates. Test affected paths and update lockfiles intentionally; avoid unrelated bulk changes when addressing one issue.
- Automate update proposals when useful, but do not auto-merge solely because CI passes. Require review for major changes, security-sensitive components, compatibility risks, or projects without adequate tests.
- Triage advisories with project context. Track accepted exceptions with rationale, an owner, and a review/expiry date.

## Supply-chain controls

- Apply the repository's policy for lockfiles, checksums, signatures, provenance, vendoring, and pinned CI actions. Reproducibility and stronger pinning are especially valuable for release-critical or privileged automation.
- Review third-party CI actions and build plugins as executable code. Use least-privilege tokens and avoid exposing secrets to untrusted code or pull-request contexts.
- Do not claim a dependency is secure merely because it is popular, pinned, scanned, or has no current advisory; combine automated data with project context and review.

## Removal and end of life

- Remove unused dependencies and obsolete exceptions when safe. Check whether they remain referenced by generated code, plugins, tooling, or downstream consumers.
- Track end-of-life runtimes and dependencies that no longer receive security fixes. Define an upgrade or isolation plan rather than relying indefinitely on unsupported components.
