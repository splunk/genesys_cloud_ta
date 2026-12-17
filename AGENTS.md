# AGENTS.md — Genesys Cloud Add-on for Splunk

Repository-specific instructions for coding agents

## Commands

Run commands from the repository root. Prefer existing `make` targets and use `make help` to see the current supported workflows

- Build the add-on into `output/`: `make build`
- Perform setup, build, and package: `make package`
- Start the Docker development environment after building: `make run`
- After changing `docs/`, run `make docs-build` to generate the static documentation site and review the output for errors.


## Testing

- Run the default unit suite: `make test`
- Run UCC modular-input functional tests: `make modinput-test`
- If a target prints a skip message, report that no tests ran.


## Documentation

- Document user-facing additions, changes, and removals in `docs/`, including modular inputs and configuration options:
    - Update the existing relevant page under `docs/`.
    - Add a dedicated section when none covers the topic.
- Do not remove files from `docs/`.
- Do not refactor the files from `docs/`.
- Map each input to its required vendor roles, API permissions, or scopes in `docs/ConfigureGenesysCloud/index.md`.
- Keep the shared sourcetype reference current in `docs/Sourcetypes/index.md`:
    - Identify the exact sourcetypes each input emits and the data they contain.
    - Include a Splunk search in the input instructions to verify collection.
- For a new or changed input:
    - Explain what it collects and which API or data source it uses.
    - Keep the format used to document other inputs.
    - Document the content similarly to other existing inputs.
    - Update affected guides and links.
- For a removed input or an updated or removed dependency:
    - Update affected guides and links.
    - Update the `docs/Upgrade/index.md` file.
    - Explain what happens to configured inputs and what users need to do to upgrade, including any changes to settings, sourcetypes, or checkpoints.
- Document how to diagnose input-specific collection failures, retry collection, and backfill data where supported in `docs/Troubleshooting/index.md`.


## Git Workflow

- Commit messages: follow [Conventional Commits](https://www.conventionalcommits.org/) (feat:, fix:, chore:, docs:, etc.)
- Pre-commit hooks must pass before committing. Run `pre-commit run --all-files` to check


## Code Style

- Use the hooks configured in `.pre-commit-config.yaml`; do not copy tool versions or hook inventories into this file
- Do not modify `.pre-commit-config.yaml` or files it explicitly references as hook configuration.
- Files selected by a hook for validation, linting, formatting, or scanning may be edited as part of the task. Run the configured hooks and address any failures.
- New and updated unit tests must use pytest. Do not introduce new `unittest.TestCase`-based tests


## Boundaries

- Do not edit the shared, template-enforced `Makefile`
- `globalConfig.json` drives UCC-generated UI and input configuration; rebuild after changing it
- Do not edit or commit files under `output/`
- Do not commit, print, or expose values from `.env`, keys, OAuth credentials or credential-bearing environment variables
- Do not edit `README.md`, `.github/`
- Never skip pre-commit hooks, or route around by adding `# noqa`, or equivalent suppressions to silence a rule you would otherwise want to disable in config
- Never introduce a nested or lower-precedence override file (e.g. an eslintConfig key in `package.json`)
