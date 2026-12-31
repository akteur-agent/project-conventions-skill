# Git workflow

Read when inspecting repository state, creating branches, staging, committing, or preparing code for review. For release tags and publishing, read [release management](../delivery/release-management.md).

## Inspect and preserve

- Read repository instructions and inspect the root, branch, and `git status` before editing or running mutating commands.
- Treat existing staged, unstaged, and untracked files as user work. Preserve them; do not discard, overwrite, or include them without understanding ownership and intent.
- Check worktree, submodule, nested repository, and monorepo boundaries so commands and file changes target the intended project.
- Follow existing branch, review, and commit policy. Do not assume branch names or direct-commit/pull-request practices.
- When a project intentionally maintains long-lived `main` and `dev` branches, document their roles and merge release changes from `main` back into `dev` after a milestone release. This keeps version bumps, changelog updates, and release fixes from drifting out of the development branch. Do not apply this to trunk-based or other branch models.
- Contributors, including outside contributors, should target the repository's documented integration branch. Do not assume pull requests target `main` or `dev`; check contribution guidance and existing project policy.

## Safe operations

- Prefer non-destructive inspection before mutation. Never use destructive cleanup, reset, or checkout operations on an unknown working tree.
- Do not amend, reset, rebase shared commits, force-push, or otherwise rewrite history unless explicitly requested and permitted by policy.
- A rejected push is not permission to rebase or retry with a different workflow. Inspect the rejection and ask before changing history or remote state.
- Resolve conflicts by understanding both sides and surrounding intent. Do not automatically choose “ours” or “theirs.” If semantics are unclear, preserve the conflict and ask.
- When a change is complete, the agent may proactively offer to commit and/or push it. State which action is proposed and include a suggested commit message. Wait for the user's approval before staging, committing, or pushing unless that exact action was already authorized and repository policy permits it.

## Stage and commit

- Stage only intended files where practical rather than blindly staging the whole working tree. Review the staged file list and diff before committing.
- Exclude unrelated work, secrets, local state, generated outputs that should not be tracked, and accidental files. If the repository intentionally tracks generated artifacts, verify they were produced from the correct sources.
- Run the applicable checks and report skipped or failed checks honestly. Check required author identity, signing, hooks, and commit format; do not change global Git settings without permission.
- Do not create a commit unless the user approves the proposal or has already explicitly authorized that action, and repository policy permits it. After a commit, verify the commit and working-tree state. A combined commit-and-push offer may be approved together; otherwise obtain separate authorization to push.

## Commit messages

Follow the repository's established convention. If none exists, Conventional Commits is an optional baseline:

```text
<type>[optional scope][!]: <imperative summary>

[optional body]

[optional footers]
```

Common types include `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, `perf`, `chore`, and `revert`.

- Make the summary concise and meaningful outside the immediate task context. Follow project casing, punctuation, and length rules.
- Use scope only when it clarifies the affected area. Keep commits logically focused when practical.
- Mark breaking changes only when a documented contract changes, and explain migration steps in a `BREAKING CHANGE:` footer or the repository's equivalent.
- Avoid secrets, private session identifiers, and confidential data in messages. Follow the project's [AI attribution](#ai-attribution) policy.
- If changelog automation parses commits, inspect its configuration; valid syntax may still be omitted or grouped unexpectedly.

Commit types do not inherently prescribe version increments. That mapping belongs to the project's release policy.

## AI attribution

Many agent harnesses add text to commits, pull requests, issues, and comments, such as `Co-Authored-By` trailers, "Generated with" lines, or links to the session.

- Treat session links and session, conversation, or run identifiers as private. Leave them out even when the harness adds them by default, unless the user explicitly wants them.
- If the harness adds attribution and neither the user nor the repository has settled it, ask once before the first commit or pull request: keep it, keep it without session details, or remove it. Record the answer where it will be found again, such as the repository's agent instructions.
- Do not remove a disclosure that the target repository requires.
- After publishing, check the resulting commit messages and pull request text. Tools and proxies can add attribution after the text was written; report what cannot be removed.
- If an identifier was already published, tell the user. Removing it from commits means rewriting history, which needs their approval, and the host may keep old commits and edit history available.
