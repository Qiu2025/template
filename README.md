# template

Starting point for new projects: CI, Dependabot, a license and the rules that
protect `main`.

## Start a project

1. Click **Use this template** → **Create a new repository**.
2. In the new repository, open **Settings**:
   - **Rules** → **Rulesets** → **New ruleset** → **Import a ruleset**: choose
     `.github/ruleset.json`, downloaded from the repository.
   - **General** → **Pull Requests**: select **Automatically delete head
     branches**.
   - **Collaborators**: invite `sqiubot`, then accept with that account.
3. Give the Claude GitHub App access to the repository.
4. Open a Claude Code session in the `sqiu-bot` environment, describe the idea,
   and ask to be interviewed before anything is built.

The first pull request then writes `AGENTS.md` for the project with a `CLAUDE.md`
that imports it, adds the project's checks to `.github/workflows/ci.yml`, and
replaces this README.
