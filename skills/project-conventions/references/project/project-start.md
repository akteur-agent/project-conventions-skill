# Project start

Read when creating a new project or making foundational choices. Start with [project-onboarding.md](project-onboarding.md) to inspect what is known and ask only about consequential gaps. For an existing project, do not apply this as a retrofit checklist.

## Define the project

- Describe the problem, intended users, expected outcomes, constraints, and non-goals. Keep requirements testable where practical.
- Identify distribution and maintenance expectations: private tool, open-source project, internal service, public product, library, or one-off experiment.
- Decide who owns the project and who can approve changes, releases, data handling, and operational actions.
- Separate necessary first-release scope from future possibilities. Avoid building speculative infrastructure before a real requirement exists.

## Naming, stack, and license

- Choose a clear name suitable for the audience, ecosystem, language, and product. Check relevant repository/package/domain availability before adoption; availability is not trademark clearance.
- Choose the stack based on requirements, existing team skills, ecosystem health, supported platforms, deployment constraints, and long-term maintenance cost. Record important trade-offs.
- Establish ownership and distribution terms before selecting a license. Explain options neutrally, check dependency and upstream license obligations, and avoid assuming a default. Seek legal advice for material uncertainty.

## Initial project assets

Add only what the project needs. Typical candidates include:

- A README with purpose, prerequisites, setup, usage, configuration, and links to deeper documentation.
- A license when the project's distribution model requires one.
- Contribution and security-reporting guidance when accepting external contributions or handling security reports.
- Agent instructions when project-specific conventions are useful for contributors or coding agents.
- CI, issue forms, pull request templates, code ownership, and a code of conduct when they support the actual team and contribution model.
- A support policy, changelog, and release workflow when users depend on published versions.

For layout, see [repository-structure.md](repository-structure.md). For setup documentation, see [../engineering/documentation.md](../engineering/documentation.md).

## CI and maintenance

- Configure CI for the actual host, branch/review model, toolchain, and release process. Run relevant quality checks and tests without duplicating expensive workflows unnecessarily.
- Add dependency scanning and update automation for ecosystems the project uses. Keep automatic merging behind explicit policy, strong checks, and appropriate human review boundaries.
- Add publishing workflows only for artifacts the project distributes. Review permissions, credentials, tag protections, recovery, and approval requirements before enabling publication.
- Define supported runtimes and dependency policy in proportion to maintenance capacity. See [environments and reproducibility](../engineering/environments-and-reproducibility.md), [dependencies and supply chain](../engineering/dependencies-and-supply-chain.md), and [support and maintenance](../operations/support-and-maintenance.md).
