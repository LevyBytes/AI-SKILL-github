# GitHub Agent Skill

![GitHub agent skill: Pull Requests + Reviews, Actions + gh CLI, APIs + Upstream PRs](.github/readme-banner.svg)

GitHub platform documentation and a scope validator for upstream pull requests, structured as 19 reference pages for AI coding agents. Scripts will be added as they are developed or contributed.

## Scope

This skill covers pull requests and reviews, branch protection and rulesets, issues and Projects, Actions workflows, the gh CLI, the REST and GraphQL APIs, apps and webhooks, and security settings. It also covers small, maintainer-friendly pull requests to other people's repositories.

## Skill Contents

| Area | Pages | Covers |
| --- | ---: | --- |
| [Repositories and branch protection](references/repositories.md) | 1 | Creating and cloning, visibility, branch protection, rulesets |
| [Upstream contributions](references/upstream-contributions.md) | 1 | Scope manifests, the narrowest change, verifying the proposed snapshot before a pull request |
| [Pull requests](references/pull-requests.md) | 1 | Opening, reviewing and merging, merge methods, CODEOWNERS, required reviews |
| [Issues and Projects](references/issues-and-projects.md) | 1 | Issues, labels, milestones, templates and forms, Projects fields and views |
| [Actions: workflow syntax](references/actions-workflow-syntax.md) | 1 | Triggers, jobs, steps, runner selection, matrices, permission declarations |
| [Actions: events and contexts](references/actions-events-and-contexts.md) | 1 | Events and activity types, `pull_request_target`, contexts and expressions |
| [Actions: runners and features](references/actions-runners-and-features.md) | 3 | Runners and `GITHUB_TOKEN` permissions, caches and artifacts, reusable workflows |
| [GitHub CLI (gh)](references/gh-cli.md) | 1 | Authentication, command groups, REST and GraphQL calls with `gh api` |
| [REST API](references/rest-api.md) | 1 | Authentication, API version headers, pagination, rate limits |
| [GraphQL API](references/graphql-api.md) | 1 | Queries and mutations, cursor pagination, REST versus GraphQL |
| [Apps and webhooks](references/apps-and-webhooks.md) | 1 | GitHub Apps versus OAuth apps, app authentication, webhook signature checks |
| [Authentication and security](references/authentication-and-security.md) | 1 | Personal access tokens, SSH keys, Dependabot, code scanning, secret scanning |
| [GitHub Pages](references/pages.md) | 1 | Publishing sources, site URLs, custom domains, HTTPS |
| [GitHub Packages](references/packages.md) | 1 | Publishing and consuming packages, ghcr.io images, package authentication |
| [Codespaces](references/codespaces.md) | 1 | `devcontainer.json` and prebuilds |
| [Organizations and administration](references/organizations-and-admin.md) | 1 | Organization and repository roles, teams, collaborators, audit logs |
| [Commit email privacy](references/commit-email-privacy.md) | 1 | Noreply addresses, author and committer checks, GH007 push rejections |

| Tool | What it does |
| --- | --- |
| `scripts/validate-upstream-pr-scope.py` | Checks a proposed change against a declared scope manifest: `preflight` reviews the manifest and prints its SHA-256 for approval, and `verify` compares the working tree, index or a commit range against the allowed and protected paths. It reads the repository through Git, so Git must be installed. Tests are in `scripts/tests/`. |
| `assets/upstream-pr-scope.json` | The scope manifest template: base revision, intent, exclusions, invariants, required checks, owner-reserved actions, allowed and protected paths |
| `evals/activation-cases.json` | Ten activation cases for checking when the skill loads |

Core Git operations such as staging, rebasing and history rewriting are in my [Git skill](https://github.com/LevyBytes/AI-SKILL-git).

## Example Queries

- "Is `pull_request_target` safe for running tests on pull requests from forks?"
- "How do I verify a webhook delivery with the `X-Hub-Signature-256` header?"
- "My push was rejected with GH007. How do I fix the commit email?"
- "Plan a minimal pull request to someone else's repository and declare its allowed paths before editing."

The skill loads automatically when a request matches its scope. It can also be called by name: `/github` in Claude Code, `$github` in Codex.

## Installation

### Installation with npx

**Requirements:** [Node.js](https://nodejs.org/en/download) 22.20 or later, and [Git](https://git-scm.com/downloads).

```sh
npx skills add LevyBytes/AI-SKILL-github
```

The [skills CLI](https://github.com/vercel-labs/skills) prompts for the agents and for project or account installation. It sends anonymous usage data to [skills.sh](https://www.skills.sh/). Set `DISABLE_TELEMETRY=1` to disable this.

### Shared Installation

One copy of the skill is stored in a central folder and linked into each agent's skills folder, so all agents and projects use the same copy.

Links also enable and disable skills on demand, so context is optimized for each task. Agents load the name and description of every linked skill into context; linking the skills a task needs keeps that context focused.

- **Enable:** link the skill into an agent's skills folder. In Claude Code and Codex, a link in a project's `.claude/skills` or `.agents/skills` folder enables it for that project.
- **Disable:** remove the link. The skill stays in the central folder, ready to be linked again.

The examples use `D:\SKILLS` on Windows and `~/SKILLS` on Linux, stored in the environment variable `$env:SKILLS` (`$SKILLS` on Linux). Any folder and variable name can be used.

A scripted installation is available from my [skill-drafting](https://github.com/LevyBytes/AI-skill-drafting) skill, which holds agent skills to a higher standard than the [Agent Skills specification](https://agentskills.io/specification) and links one copy to all your agents to save storage space and share improvements. One command saves the variable, creates the folders, clones the skill and links it into `~/.claude/skills` and `~/.agents/skills`. A second command links it for Google Antigravity. `--skills-root` sets the folder and `--variable` sets the variable name.

<details>
<summary>Windows directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```powershell
   Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
   ```

2. Preview the plan:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-github --skills-root "D:\SKILLS" --variable SKILLS
   ```

3. Install the skill:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-github --skills-root "D:\SKILLS" --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-github --skills-root "D:\SKILLS" --variable SKILLS --into "$HOME\.gemini\config\skills" --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` for the Windows account:

   ```powershell
   setx SKILLS "D:\SKILLS"
   ```

2. Set `SKILLS` in the current terminal:

   ```powershell
   $env:SKILLS = "D:\SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path $env:SKILLS
   ```

4. Clone the skill:

   ```powershell
   git clone https://github.com/LevyBytes/AI-SKILL-github "$env:SKILLS\github"
   ```

5. Create the Claude Code skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
   ```

6. Link the skill for Claude Code:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.claude\skills\github" -Target "$env:SKILLS\github"
   ```

7. Create the skills folder shared by the other agents:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
   ```

8. Link the skill for the other agents:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.agents\skills\github" -Target "$env:SKILLS\github"
   ```

9. Create the Google Antigravity skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills"
   ```

10. Link the skill for Google Antigravity:

    ```powershell
    New-Item -ItemType Junction -Path "$HOME\.gemini\config\skills\github" -Target "$env:SKILLS\github"
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```powershell
  (Get-Item "$HOME\.claude\skills\github").Delete()
  ```

- Disable the skill in the other agents:

  ```powershell
  (Get-Item "$HOME\.agents\skills\github").Delete()
  ```

- Disable the skill in Google Antigravity:

  ```powershell
  (Get-Item "$HOME\.gemini\config\skills\github").Delete()
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

<details>
<summary>Linux directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```sh
   curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
   ```

2. Preview the plan:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-github --skills-root ~/SKILLS --variable SKILLS
   ```

3. Install the skill:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-github --skills-root ~/SKILLS --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-github --skills-root ~/SKILLS --variable SKILLS --into ~/.gemini/config/skills --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` in `~/.bashrc`:

   ```sh
   echo 'export SKILLS="$HOME/SKILLS"' >> ~/.bashrc
   ```

2. Set `SKILLS` in the current terminal:

   ```sh
   export SKILLS="$HOME/SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```sh
   mkdir -p "$SKILLS"
   ```

4. Clone the skill:

   ```sh
   git clone https://github.com/LevyBytes/AI-SKILL-github "$SKILLS/github"
   ```

5. Create the Claude Code skills folder:

   ```sh
   mkdir -p ~/.claude/skills
   ```

6. Link the skill for Claude Code:

   ```sh
   ln -s "$SKILLS/github" ~/.claude/skills/github
   ```

7. Create the skills folder shared by the other agents:

   ```sh
   mkdir -p ~/.agents/skills
   ```

8. Link the skill for the other agents:

   ```sh
   ln -s "$SKILLS/github" ~/.agents/skills/github
   ```

9. Create the Google Antigravity skills folder:

   ```sh
   mkdir -p ~/.gemini/config/skills
   ```

10. Link the skill for Google Antigravity:

    ```sh
    ln -s "$SKILLS/github" ~/.gemini/config/skills/github
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```sh
  rm ~/.claude/skills/github
  ```

- Disable the skill in the other agents:

  ```sh
  rm ~/.agents/skills/github
  ```

- Disable the skill in Google Antigravity:

  ```sh
  rm ~/.gemini/config/skills/github
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

## Supported Agents

| Agent | Skills folder |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` |
| [Google Antigravity](https://antigravity.google/docs/skills) | `~/.gemini/config/skills` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` |
| [Grok Build](https://docs.grok.com/build/agents-window/skills) (formerly Cursor) | `~/.agents/skills` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` |

## Skill Conformance

This skill meets the [Agent Skills specification](https://agentskills.io/specification), the open standard originally developed by Anthropic, and exceeds its format requirements.

## Contributing

Pull requests are accepted from approved contributors. Open an issue that describes the proposed change; the maintainer reviews the issue and the GitHub account before approval. See [CONTRIBUTING](.github/CONTRIBUTING.md). This is to deal with the unsolicited advertisements and bot spam that now permeate the GitHub community.

## Sources and License

The reference pages are interpreted from the [official documentation](https://docs.github.com/en). Report errors by opening an issue.

GitHub Agent Skill is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
Copyright (c) 2026 David Levy (LevyBytes) and the GitHub Agent Skill contributors. Required notices are in [NOTICE](NOTICE).

This skill is part of my [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library, which supports my [SAVMI](https://github.com/LevyBytes/agent-kaizen/blob/HEAD/docs/KAIZEN_SYSTEM.md) framework.
