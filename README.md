# Project Conventions

General-purpose software project guidance packaged as an [Agent Skills](https://agentskills.io/) skill and Claude Code plugin. It covers project onboarding, repository structure and Git, engineering practices, application design, integrations, operations, and releases. The skill is opinionated but conditional: inspect each target repository and follow its applicable policies rather than applying every recommendation universally.

## Install in Claude Code

This repository hosts the marketplace catalog. Its plugin entry points to this GitHub repository as an external plugin source so Claude Desktop and the Claude Code CLI sync/install paths can both resolve it. Review the repository and plugin source before installing. In Claude Code, open `/plugin`, go to the **Marketplaces** tab, choose **Add marketplace**, select GitHub, and enter `dablincx/project-conventions-skill`. Confirm any marketplace trust prompt after reviewing the source.

After adding the marketplace, install **Project Conventions** from the **Discover** tab. In Claude Code sessions that support the marketplace flag, add the marketplace and install the plugin in one step:

```text
/plugin install project-conventions --marketplace dablincx/project-conventions-skill
```

From a terminal, add the GitHub repository as a marketplace and install the plugin for your user:

```text
claude plugin marketplace add dablincx/project-conventions-skill
claude plugin install project-conventions@project-conventions-marketplace
```

In Claude Desktop, add the marketplace from its GitHub owner/repository in **Customize → Plugins → Add → Add marketplace**, then sync. The marketplace name used in Claude Code is `project-conventions-marketplace`.

For a repository-shared installation, add `--scope project` to the install command and commit the resulting `.claude/settings.json` only if you want the plugin enabled for collaborators. Each collaborator must still add the marketplace and install the plugin on their own machine.

The plugin exposes the skill as `/project-conventions:project-conventions`. Claude can also load it automatically when its description matches the task. Verify installation with `claude plugin list` or `/plugin`; confirm **Project Conventions** is enabled. If an open session does not see an install or update, run `/reload-plugins` or start a new session.

To remove the plugin and marketplace later:

```text
claude plugin uninstall project-conventions@project-conventions-marketplace
claude plugin marketplace remove project-conventions-marketplace
```

## Install with Hermes Agent

Hermes can install the skill directly from this GitHub repository:

```text
hermes skills install dablincx/project-conventions-skill/skills/project-conventions
```

Hermes also discovers project skills under `.agents/skills/` and `.hermes/skills/` in trusted projects. This repository keeps the portable skill in `skills/project-conventions/`; install it with the command above, configure `skills/` as an external skills directory, or copy the skill folder into one of those project-local locations. Project-local skills require explicitly trusting the repository with `hermes skills trust`.

## Install with the `npx skills` CLI

Install into the current project:

```text
npx skills add dablincx/project-conventions-skill --skill project-conventions
```

For a user-global install, add `-g`. To target Claude Code specifically, add `-a claude-code`. Preview what the CLI discovers first:

```text
npx skills add dablincx/project-conventions-skill --list
```

## Reference topics

- **Project:** onboarding questions, project start, repository structure, Git, and upstream contributions.
- **Engineering:** architecture, APIs and contracts, migrations, testing, dependencies, reproducible environments, CI, and documentation.
- **Applications:** design, data/privacy, security, UX/accessibility/localization, AI, websites, and money.
- **Integrations:** Discord bots and MCP servers, in separate guides.
- **Operations:** containers, deployment/hosting, observability/incidents, and support lifecycle.
- **Delivery:** release management and optional release automation setup.

Browse [`skills/project-conventions/references/README.md`](skills/project-conventions/references/README.md) for the full index. The skill entrypoint is [`skills/project-conventions/SKILL.md`](skills/project-conventions/SKILL.md); Claude Code plugin and marketplace manifests are under `.claude-plugin/`.

## License

The skill and its written materials are licensed under [CC BY-SA 4.0](LICENSE).
