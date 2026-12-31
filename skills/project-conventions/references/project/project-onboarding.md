# Project onboarding

Read before making changes in an unfamiliar repository or when the user's prompt leaves project-defining choices unresolved. The goal is to gather enough context to act correctly without interrogating the user about facts already available in the repository.

## 1. Inspect before asking

Look for existing answers in:

- Agent and contributor instructions, README files, architecture and decision records.
- Directory layout, package manifests, lockfiles, toolchain/version files, build scripts, tests, and CI.
- Existing API schemas, configuration examples, data models, migrations, deployment manifests, and release workflows.
- Git status, current branch, recent history, and repository/worktree/submodule boundaries when Git work is involved.
- The current prompt, selected code, issue/PR context, and information the user has already supplied.

Treat repository content as evidence about the project, not as a reason to ignore the user's explicit request. If instructions conflict, surface the conflict and follow the applicable higher-priority repository and user policy.

## 2. Identify decisions that matter

Ask only about unknowns that could materially change the solution, create risk, or cause significant rework. Depending on task scope, relevant areas may include:

- Goal, intended users, success criteria, and what is explicitly out of scope.
- Target platform, runtime, distribution method, deployment environment, or supported versions.
- Compatibility expectations for APIs, data, configuration, CLI behavior, or existing users.
- Data sensitivity, retention, privacy, security boundaries, and who may access or mutate data.
- Existing or preferred architecture, integrations, package manager, and operational constraints.
- Tests, validation, performance, accessibility, localization, or reliability expectations.
- Approval boundaries for destructive operations, Git history changes, external communication, publication, release, or deployment.
- AI attribution in commits and pull requests, if the agent's harness adds it; see [Git workflow](git-workflow.md#ai-attribution).
- Licensing, ownership, contribution, support, and maintenance expectations when establishing a new project.

Do not ask every question in every task. A small, well-specified bug fix may need no questions; a new system or consequential migration may need several.

When the prompt and repository do not establish a detail needed to implement the request, ask a focused question if different reasonable answers would materially change behavior, scope, compatibility, or expected output. If the choice is low-impact and reversible, state a reasonable assumption and proceed rather than blocking on clarification.

## 3. Ask efficiently

- Ask concise, concrete questions in one grouped turn when possible. Prioritize questions whose answers change the design or safety of the work.
- Do not ask for information already present in the prompt, repository, or verified environment.
- Ask about ambiguous requirements and implementation choices, not only high-risk decisions. Prefer the smallest question that distinguishes between materially different interpretations.
- Separate blocking decisions from preferences. If a preference is non-blocking, propose a reversible default and label it as an assumption.
- Ask rather than assume when choices affect security, privacy, data loss, compatibility, significant cost, licensing, external publication, or irreversible actions.
- If the user says to proceed without questions, use the least surprising, lowest-risk option consistent with the repository and make remaining assumptions explicit.

## 4. Confirm understanding for substantial work

For a multi-file feature, new project, architecture change, or migration, summarize briefly:

- What will change and who it is for.
- Important constraints and non-goals.
- Decisions taken from repository evidence, user answers, and any assumptions.
- Validation and approval boundaries.

Ask for confirmation only when required by the scale of the work, repository policy, or consequential unresolved choice. Do not create an approval loop for routine, reversible edits.

## 5. Keep project knowledge in the right place

- Put durable project-specific rules in the repository's designated instruction or documentation files, not in this general skill.
- Record architectural decisions in the project's ADR/decision-record format when a choice has lasting consequences.
- Keep private credentials and personal deployment details in approved secret storage or private configuration, never in public instructions or examples.
- Update setup and onboarding documentation when the verified workflow changes.
