# Contributing to Crucible

Thanks for helping improve Crucible. Contributions to every public Crucible repository are welcome.

## Start with the project guide

Search existing issues before opening a new one. Use the bug report or feature request form so maintainers get the details they need. Use the Field report issue form to share how you use the tools; the Field reports discussion category will be an alternative once org Discussions is enabled. Do not use a public issue for a security report; follow the [security policy](https://github.com/crucibledx/.github/blob/main/SECURITY.md).

All participants are expected to follow the [Contributor Covenant Code of Conduct](https://github.com/crucibledx/.github/blob/main/CODE_OF_CONDUCT.md).

These repositories have project-specific contributor guides:

- [Forge CLI](https://github.com/crucibledx/forge-cli/blob/main/CONTRIBUTING.md)
- [Forge Skills Starter](https://github.com/crucibledx/forge-skills-starter/blob/main/CONTRIBUTING.md)
- [Crucible web](https://github.com/crucibledx/web/blob/main/CONTRIBUTING.md)

For every other repository, start with its `README.md`. When present, `AGENTS.md` explains the project layout and `.factory/loop-contract.md` lists its required checks and repository-specific rules.

## Set up and build

Clone the repository and install the prerequisites and dependency versions named in its project guide or README:

```sh
git clone https://github.com/crucibledx/<repository>.git
cd <repository>
```

Use the project's documented package manager or task runner. Bun-based projects generally use `bun install`; Ember is written in Go and documents `make build` in its [build-from-source guide](https://github.com/crucibledx/ember#build-from-source). Do not substitute a different package manager or update lockfiles unrelated to your change.

Before marking a pull request ready, run every applicable check documented by the repository: formatting, linting, type checking, tests, and build. Ember's full check is `make check`. Add or update tests for changed behavior, and keep generated files only when the project requires them.

## Branch and pull request flow

1. Fork the repository if needed, then create a focused branch from `main`.
2. Make small, coherent commits that follow the repository's existing commit style.
3. Open a draft pull request and complete its template, including the linked issue and exact test commands.
4. Mark the pull request ready only after the required local checks pass. Keep the change within the issue's scope.
5. Respond to review feedback and push follow-up commits without force-pushing.

Maintainers review and merge pull requests. Do not push directly to `main`, merge your own pull request, create release tags, or publish packages; releases are handled by maintainers.

## Keep contributions safe and useful

Match the surrounding code and documentation style. Update user-facing documentation when behavior, commands, configuration, or setup changes. Never commit credentials, secrets, private setup files, or unrelated local changes.
