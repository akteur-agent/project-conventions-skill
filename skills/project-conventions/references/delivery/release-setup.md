# Optional release automation setup

Read [release-management.md](release-management.md) first. This is a planning checklist, not a workflow to copy unchanged.

## Decide what the project needs

- Whether the project publishes versioned artifacts and which ecosystems consume them.
- Version source of truth, version scheme, and prerelease behavior.
- Changelog ownership: curated notes, generated notes, or a hybrid.
- Build artifacts, supported platforms, signing/provenance needs, and publishing targets.
- Who may approve, tag, publish, deploy, and roll back.
- Required tests, security checks, permissions, and credentials.

Keep working tooling. Do not introduce version bump scripts, release branches, generated changelogs, container publishing, or signing merely because a template includes them.

## Implementation safeguards

- Prefer ecosystem-supported version/release tools. Update intended fields explicitly; do not use broad text replacements such as the first `version =` in a TOML file.
- Control release-tool and action versions according to repository policy. Verify current supported versions and review third-party actions as executable code.
- Separate build/test permissions from publishing permissions. Grant write access only to jobs that need it; protect tags and deployment environments.
- Keep credentials out of source, logs, build arguments, and release notes. Prefer short-lived identity federation when supported.
- Provide preview/dry-run output and inspect version changes, notes, artifacts, tags, and destinations before consequential actions.
- Do not publish solely because a tag exists unless tag creation is protected and that behavior is explicitly intended.
- Test workflows without publishing and document recovery from partial releases.

## Optional git-cliff and GitHub Actions

If the repository uses Conventional Commits and selects git-cliff, tailor parser rules to its commit types and release-note audience. Verify breaking changes are represented accurately. Generated output still requires review.

For GitHub-hosted repositories, a release workflow may build and publish artifacts after approved tags or environments. Check current Actions syntax, action versions, permissions, plan requirements, and attestation support at setup time. Omit publishing jobs for artifact types the project does not ship.

## Verify before adoption

1. Confirm there is no conflicting version or release source of truth.
2. Confirm tools fit the package manager, project layout, and supported platforms.
3. Run preview and validation without publishing.
4. Review generated files and lockfile changes for unrelated edits.
5. Verify permissions, tag protections, secret handling, and approval boundaries.
6. Document manual recovery and rollback/forward-recovery steps.
