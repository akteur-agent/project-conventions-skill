---
name: project-conventions
description: "General software project conventions for repository structure, Git workflows, commits, changelogs, releases, implementation, security, money, bots and MCP, websites, Docker, and testing. Use when starting or changing a software project; inspect and follow its existing instructions before applying these defaults."
license: CC-BY-SA-4.0
---

# Project conventions

General-purpose baseline for software projects, not a mandatory template. Instructions and policies in the target repository (such as `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, or existing build and release workflows) take precedence where they apply. Inspect the repository before advising or changing it. Do not retrofit an established project to match these preferences unless the user asks.

Tags: software, development, project conventions.

Apply only guidance that fits the project, its users, risk, lifecycle, platform, and team. Ask when a choice materially changes scope, compatibility, cost, data handling, or operational risk.

Two useful project categories:

- **App with releases:** other people install or run versions of it.
- **Small repo:** scripts, small tools, personal sites, experiments.

If it is unclear which one a new project is, ask.

## Read when needed

Load only the references relevant to the current task. Read them before making recommendations or changes in that area.

### Project and repository

- Starting or onboarding to a project: [project onboarding](references/project/project-onboarding.md)
- Project purpose, scope, naming, stack, license, and initial assets: [project start](references/project/project-start.md)
- Repository layout and monorepo boundaries: [repository structure](references/project/repository-structure.md)
- Git safety, staging, branch/review flow, and commits: [Git workflow](references/project/git-workflow.md)
- Forks and upstream contribution process: [upstream contributions](references/project/upstream-contributions.md)

### Engineering

- Architecture and decision records: [architecture and design](references/engineering/architecture-and-design.md)
- APIs, CLIs, and interface contracts: [APIs and contracts](references/engineering/api-and-contracts.md)
- Compatibility, data migrations, and rollout: [compatibility and migrations](references/engineering/compatibility-and-migrations.md)
- Testing, quality gates, and test data: [testing and quality](references/engineering/testing-and-quality.md)
- Dependency selection, upgrades, and supply chain: [dependencies and supply chain](references/engineering/dependencies-and-supply-chain.md)
- Toolchains, environments, and reproducible setup: [environments and reproducibility](references/engineering/environments-and-reproducibility.md)
- Build artifacts and CI workflows: [build and CI](references/engineering/build-and-ci.md)
- README, guides, references, and examples: [documentation](references/engineering/documentation.md)

### Applications and integrations

- App behavior, configuration, and resilience: [application design](references/application/application-design.md)
- Data lifecycle, privacy, export, and deletion: [data and privacy](references/application/data-and-privacy.md)
- Accounts, secrets, security controls, and security testing: [application security](references/application/security.md)
- Interface quality, accessibility, and localization: [UX, accessibility, and localization](references/application/ux-accessibility-and-localization.md)
- AI provider integration and model behavior: [AI features](references/application/ai-features.md)
- SEO, web performance, analytics, and consent: [websites](references/application/websites.md)
- Exact amounts, payments, and trading: [money](references/application/money.md)
- Discord bot conventions: [Discord bots](references/integrations/discord-bots.md)
- MCP transport and server tools: [MCP servers](references/integrations/mcp-servers.md)

### Operations and delivery

- Dockerfiles, images, and Compose: [containers](references/operations/containers.md)
- Hosting, deployment authorization, backups, and recovery: [deployment and hosting](references/operations/deployment-and-hosting.md)
- Logs, metrics, alerts, and incident response: [observability and incidents](references/operations/observability-and-incidents.md)
- Supported versions, security reporting, and end of life: [support and maintenance](references/operations/support-and-maintenance.md)
- Versioning, changelogs, and release publication: [release management](references/delivery/release-management.md)

For important long-lived architectural choices, record context, options, decision, and consequences using the repository's existing decision-record format.

## Where conventions are stored

- **This skill:** general conventions only. Update it when a general convention changes or a new one is agreed. Put the change in the file that covers the topic; keep only rules that apply to almost every task in SKILL.md.
- **The repo's instructions:** everything specific to that project, such as build facts, architecture decisions and exceptions to this skill. Use the instruction-file convention supported by the agent and repository (for example `AGENTS.md` or `CLAUDE.md`).
- **Memory:** project details that do not belong in the repo, such as private or deployment information.

Never add per-project entries here.

## Sensitive information

- Do not commit secrets, credentials, private personal information, or confidential operational details. Use approved secret management and clearly fake placeholders in examples.
- Whether a hostname, provider, person's name, or other detail is sensitive depends on context and publication policy; do not assume every such value is public-safe or secret by definition.
- Keep agent session links and identifiers out of commits, pull requests, issues, and comments, even when the harness adds them by default. If the harness adds other AI attribution, ask the user once whether to keep it; see [Git workflow](references/project/git-workflow.md#ai-attribution).
- Before publishing a repository that was private, review its current files and relevant history for secrets and confidential information. Revoke or rotate any exposed secret; removing it from the latest tree is not enough.

Git workflows, commit conventions, and repository structure are covered in [project/git-workflow.md](references/project/git-workflow.md) and [project/repository-structure.md](references/project/repository-structure.md). Do not commit, push, rebase, tag, publish, or deploy merely because a task appears complete. Follow repository policy and obtain authorization for consequential actions.

## Working in a repo

Ask before:

- force-pushing or rewriting history
- changing the stack or architecture
- deleting a feature

Make requested, in-scope edits without unnecessary approval pauses. Ask before actions that change architecture or compatibility, delete user data or valuable functionality, alter shared history, or publish changes.

- Use the repository's existing language, package manager, formatter, linter, type checker, build system, and test conventions. For new projects, choose maintained tools that fit the ecosystem and team; explain material trade-offs.
- Add a dependency only when it provides value; consider maintenance, security, license, size, and whether existing platform capabilities suffice. Keep manifests and lockfiles consistent.
- If blocked, report what was tried and the evidence for the likely cause; ask for input when the next step depends on a consequential choice or unavailable access.
- Use invented, non-sensitive test data. Do not copy real personal data into tests or examples without authorization and a valid need.
- Prefer clear structure and types appropriate to the language and project. Add comments and API documentation where they explain non-obvious behavior or are required by project policy.
- Track follow-up work in the repository's existing issue tracker or task system. Do not create a `TODO.md` solely to satisfy this skill.

A change is ready to report when these applicable checks are complete:

1. Run or exercise the affected behavior when the project and environment support it; state clearly what could not be exercised.
2. Run relevant checks that exist, such as tests, lint, formatting, type checking, or builds; report any skipped or failing checks.
3. Update user or developer documentation and tracked follow-up items when the change makes them necessary.
4. Review the full diff for unintended changes, security issues, and unfinished work.

Report what changed, relevant verification, how to try it when applicable, and remaining limitations. Releases require the repository's process and authorization; see [delivery/release-management.md](references/delivery/release-management.md).

## Tests

- Test behavior at appropriate levels for the risk and architecture. Add regression tests for reproducible defects when practical.
- Use coverage thresholds only when they measure a meaningful project goal; coverage percentage alone does not prove correctness.
- For security-sensitive behavior, test authorization boundaries, malformed input, failure paths, and secret handling in an authorized local or test environment.

## Commit messages

Follow the repository's commit message rules. If none exist, use the optional Conventional Commits baseline in [project/git-workflow.md](references/project/git-workflow.md). Commit types do not inherently determine version increments; that mapping belongs to the project's versioning and changelog policy.
