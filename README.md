# Project Template

A language-agnostic starting point with a Linux Dev Container, a shared toolchain, and repository checks.

[Use this template](https://github.com/HYP3R00T/project-template/generate) · [Development guide](docs/development.md)

[![Quality Gate](https://img.shields.io/github/actions/workflow/status/HYP3R00T/project-template/ci.yml?branch=main&label=Quality%20Gate)](https://github.com/HYP3R00T/project-template/actions/workflows/ci.yml)

## Quick start

1. Create a repository from this template and clone it.
2. With Docker running, open the checkout in VS Code with the Dev Containers extension and select **Dev Containers: Reopen in Container**.
3. From the repository root, verify the setup with `mise exec -- prek run --all-files`.
4. Add the runtimes, dependencies, and checks your project requires.

For local setup and tool commands, see the [development guide](docs/development.md).

## License

[MIT](LICENSE)
