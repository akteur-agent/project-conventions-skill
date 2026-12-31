# Environments and reproducibility

Read when setting up development, CI, test, staging, or production environments, or when a build works only on one machine.

## Runtime and toolchain support

- Document supported operating systems, language/runtime versions, and required external tools. Choose a support range the team can actually test and maintain.
- Pin or constrain tool versions where reproducibility or compatibility requires it. Prefer ecosystem-supported version files and package-manager mechanisms over undocumented global state.
- Keep environment-specific configuration separate from application defaults and secrets. Make precedence between defaults, local config, environment variables, and platform settings explicit.

## Reproducible setup

- Provide a clear path to install dependencies, configure a local environment, run the application, and execute relevant checks.
- Use lockfiles and deterministic build settings where supported. Avoid relying on manually installed global packages or files outside the repository without documenting them.
- Keep generated artifacts reproducible from tracked inputs. If generation depends on external services, document the dependency and expected outputs.
- CI should use the same supported toolchain and meaningful commands as local development. Explain differences that cannot be avoided.

## Environment separation

- Separate development, test, staging, and production credentials, data, and service endpoints where those environments exist. Tests should default to isolated or disposable data.
- Do not copy production secrets or personal data into local/test environments unless explicitly authorized and protected by policy. Prefer synthetic or properly anonymized fixtures.
- Make dangerous modes and production targets explicit. A command that can mutate production should identify the target and require the authorization required by the project.
- Avoid environment-specific paths and credentials in tracked files. Use documented examples with nonfunctional placeholders.

## Troubleshooting and upgrades

- Capture exact toolchain versions and commands needed to reproduce build or test failures.
- Upgrade runtimes and build tools through a reviewed change. Check compatibility, deprecations, lockfile changes, CI images, and deployment environments together.
- When setup fails, report the missing prerequisite or environmental difference rather than silently installing system-wide tools or changing global configuration.
