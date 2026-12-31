# Project Conventions

Portable project conventions packaged as an [Agent Skills](https://agentskills.io/) skill and a Claude Code plugin. The skill contains general guidance for software repositories and references focused on project setup, apps, security, money, bots and MCP, websites, Docker, and releases.

## Install in Claude Code

In Claude Code, open `/plugin`, choose **Add marketplace from GitHub**, and enter the GitHub owner and repository for this project. Then install **Project Conventions** from the marketplace. From a terminal, you can instead add the marketplace and install its plugin with these commands after the repository has been published:

```text
claude plugin marketplace add OWNER/REPOSITORY
claude plugin install project-conventions@project-conventions-marketplace
```

In the UI, select `project-conventions` in the marketplace list to install. The plugin provides the skill as `/project-conventions:project-conventions`; Claude can also load it when its description matches the task.

## Use with other Agent Skills clients

The portable skill is in `skills/project-conventions/`. Copy that whole directory, including `references/`, into a compatible client's skills location. The required skill entrypoint is `skills/project-conventions/SKILL.md`.

### Hermes Agent

To install this skill from the published GitHub repository using Hermes' Skills Hub:

```text
hermes skills install OWNER/REPOSITORY/skills/project-conventions
```

For repository-local use, Hermes also discovers `.agents/skills/` and `.hermes/skills/` under a trusted project root. The skill currently lives in `skills/`, so you can install it with the command above or configure `skills/` as an external skill directory in `~/.hermes/config.yaml`. Hermes project skills require explicitly trusting the repository with `hermes skills trust`.

### `npx skills` CLI

Install the named skill from the published GitHub repository into the current project:

```text
npx skills add OWNER/REPOSITORY --skill project-conventions
```

Add `-g` for a user-global install, or `-a claude-code` to target Claude Code specifically. Preview discovered skills first with `npx skills add OWNER/REPOSITORY --list`.

These commands require the repository to be published and replace `OWNER/REPOSITORY` with its GitHub owner and repository name. Neither CLI install is run automatically by this repository.

## Contents

- `skills/project-conventions/SKILL.md`: entrypoint and routing guide.
- `skills/project-conventions/references/`: topic-specific conventions loaded as needed.
- `.claude-plugin/plugin.json`: Claude Code plugin metadata.
- `.claude-plugin/marketplace.json`: marketplace catalog entry for this repository.

The guidance is general-purpose and opinionated. Apply the target repository's own instructions and policies where they take precedence.

## License

The skill and its written materials are licensed under [CC BY-SA 4.0](LICENSE).
