# Development

Run commands from the repository root with mise activated. Mise resolves the tool versions recorded in [`mise.lock`](../mise.lock).

## Setup

### Local development

1. Install Git and [mise](https://mise.jdx.dev/).

2. Activate mise with `eval "$(mise activate bash)"` in Bash or `eval "$(mise activate zsh)"` in Zsh.

3. Review [`mise.toml`](../mise.toml), then install the tools and Git hooks.

    ```sh
    mise trust mise.toml
    mise install
    prek install
    ```

The Bash shell-entry hook also registers missing Git hooks when mise is activated.

### Dev Container

1. Install Docker, VS Code, and the Dev Containers extension.
2. Open the checkout and select **Dev Containers: Reopen in Container**. The post-create script trusts the mise configuration, installs the tools, and registers the Git hooks.

## Checks by file type

### Markdown

Run `rumdl check README.md docs` to lint the README and documentation.

### TOML

Run `tombi lint <paths>` to check TOML. Use `tombi format <paths>` to apply formatting.

### JSON and JSONC

Run `biome check <paths>` for lint and formatting checks. Use `biome format --write <paths>` to apply formatting.

### YAML

Run `prek run check-yaml --files <paths>` to validate YAML syntax.

### Shell scripts

Run `shellcheck scripts/*.sh` to lint the Bash scripts.

## Hooks and CI

- [`prek.toml`](../prek.toml) defines the hook suite, including file hygiene, private-key detection, and syntax checks. Prek manages Commitizen in an isolated environment to enforce Conventional Commits.
- Run `prek run --all-files` to check tracked files. Use `prek run --files <paths>` to include untracked files. Some hooks fix whitespace or line endings. Review any edits and rerun the checks.
- GitHub Actions runs the same all-files check on pull requests and pushes to `main`.

## Documentation

Add design documents under `docs/designs/` and link them from the [design index](designs/SITEMAP.md).
