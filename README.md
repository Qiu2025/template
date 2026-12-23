# template

Starting point for new projects: CI, Dependabot, a license and the rules that
protect `main`.

## Start a project

1. Click **Use this template** → **Create a new repository**.
2. In the new repository, open **Settings**:
   - **Rules** → **Rulesets** → **New ruleset** → **Import a ruleset**: choose
     `.github/ruleset.json`, downloaded from the repository.
   - **General** → **Pull Requests**: under **Allow squash merging**, set the
     default commit message to **Pull request title**. Also select
     **Automatically delete head branches**.
   - **Collaborators**: invite `sqiubot`, then accept with that account.
3. Give the Claude GitHub App access to the repository.
4. Open a Claude Code session in the `sqiu-bot` environment and start with:

   > I want to build … Read the README, then interview me before you build
   > anything.

## First pull request

- Write `AGENTS.md` for the project, and a `CLAUDE.md` that imports it.
- Put all checks behind one command, such as `scripts/check.sh`, and run it in
  `.github/workflows/ci.yml`.
- Add its package manager to `.github/dependabot.yml`, and its build output to
  `.gitignore`.
- Remove `LICENSE` if the project is private.
- Replace this README.
