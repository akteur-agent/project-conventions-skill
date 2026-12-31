# Release management

Read before changing version numbers, changelogs, tags, release artifacts, or publishing. First inspect the project's existing release policy and tooling; preserve it unless the user asks to change it.

## Versioning and compatibility

- Use the established version scheme. SemVer is useful when users rely on a compatibility contract, but is not required for every repository.
- If adopting SemVer, define breaking changes, compatible features, fixes, prereleases, and initial-version expectations for the actual public interface.
- Keep versions consistent across manifests, artifacts, and tags according to ecosystem conventions. Use supported tooling and review every modified file.
- Never move or reuse a published tag or version. Follow the ecosystem recovery process for a defective release, commonly publishing a new version.
- For supported public contracts, document compatibility and migration expectations. Deprecation windows should fit the release cadence and risk; security, privacy, legal, and data-integrity concerns may justify faster removal.

## Changelog and release notes

- Follow the established changelog ownership and generation process. Do not replace hand-maintained release history with generated output without approval.
- Write for the intended users: describe notable features, fixes, security updates, behavior changes, and migration actions. Omit internal noise unless the audience benefits from it.
- If generating notes from commits, inspect parser/configuration behavior and review output for omissions, duplicates, misleading wording, and breaking-change details.
- Keep release notes, migration guides, examples, and supported-version documentation consistent.

## Release contents

Select artifacts for the actual audience and supported platforms. Installers, portable archives, container images, checksums, signatures, and build attestations are options when useful. Verify current host, platform, and plan support before enabling them.

Maintain release branches only when the project supports multiple release lines and has an explicit maintenance policy.

## Publishing safeguards

- Publish only under repository authorization and user instruction. A passing test suite does not itself authorize tags, package publication, image pushes, or deployment.
- Before release, verify version consistency, relevant tests/builds, notes, artifact contents, permissions, credentials, and rollback/forward-recovery procedures.
- Preview generated changes and inspect the complete diff before creating release commits or tags. Use the documented command/workflow.
- Separate validation permissions from publish permissions. Protect tags/environments and require approvals according to project policy.
- After publishing, verify artifacts and workflow results, then report version and any limitations.

## Introducing release automation

For a new process, agree on versioning, changelog ownership, platforms, approval gates, publishing host, and artifact requirements first. [release-setup.md](release-setup.md) contains optional GitHub/git-cliff setup guidance; use it only when its assumptions fit and the user approves the tooling.
