# Repository structure

Read when navigating, creating, or reorganizing source trees, especially in monorepos or framework-managed projects.

## Understand ownership and boundaries

- Locate the repository root and read root and package-level instructions before editing. Check for nested repositories, worktrees, submodules, generated trees, and monorepo package boundaries.
- Find the source of truth for generated files, schemas, clients, assets, and build outputs. Edit source inputs and regenerate outputs using the project toolchain when appropriate.
- Check package-specific scripts, tests, release processes, and dependency boundaries before making cross-package changes.

## Choose and preserve layout

- Preserve established structure unless it blocks the requested change or is clearly inconsistent with the framework's conventions. Avoid broad reorganizations during unrelated feature work.
- For new projects, choose the simplest layout that makes ownership and dependencies understandable. Group by domain/feature when work commonly spans layers; group by technical layer when the framework or team benefits from that. Hybrid layouts are valid.
- Keep dependency direction explicit and avoid cycles. Put shared code in a shared module only when it has a clear contract and multiple real consumers.
- Avoid speculative layers, empty directories, and generic catch-alls such as `misc` or `common` when a domain-specific home is clearer.

## Place files intentionally

- Follow framework conventions for application source, tests, migrations, configuration, documentation, and generated output.
- Keep test fixtures separate from production data and generated artifacts distinguishable from authored source.
- Keep root-level files purposeful. Add governance and workflow files when the audience, risk, or contribution process benefits from them; do not treat a template checklist as mandatory.
- Use stable, descriptive names consistent with the language and repository. Avoid encoding machine-specific paths or environment details into tracked structure.

## Reorganization safety

- Before moving or renaming files, locate imports, references, build configuration, tests, docs, CI paths, packaging rules, and external consumers that may depend on them.
- Preserve history where the VCS supports it, update all references, and run the checks that exercise discovery/build/package behavior.
- Do not move framework-generated or vendor-managed paths without understanding regeneration and upgrade behavior.
- Keep structural changes scoped and review the full file move/delete list before applying them.
