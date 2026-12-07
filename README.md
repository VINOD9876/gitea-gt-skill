# gitea-gt-skill

Agent skill for [`gt`](https://gitea.com/gitea/cli), the official Gitea CLI, packaged for discovery and installation via [skills.sh](https://skills.sh/).

## Installation

Install with the `skills` CLI:

```sh
# Install in the current project
npx skills add VINOD9876/gitea-gt-skill

# Install globally for all projects
npx skills add VINOD9876/gitea-gt-skill -g

# Preview discovered skills without installing
npx skills add VINOD9876/gitea-gt-skill --list
```

## What's Included

- `skills/gt/SKILL.md` — Core agent rules, quick-start workflows, authentication/targeting, exit codes, and validation checklist for `gt`.
- `skills/gt/references/monitoring.md` — PR checks, Actions run/job logs, watching, rerunning, and artifacts.
- `skills/gt/references/resources.md` — Issues, pull requests, inline reviews, merges, repos, releases, and wiki pages.
- `skills/gt/references/search.md` — Searching issues/PRs and checking open work with `gt status`.
- `skills/gt/references/automation.md` — Running `gt` in CI/scripts with `GITEA_TOKEN` and dispatching workflows.
- `skills/gt/references/api.md` — Raw Gitea REST API calls with `gt api`.
- `skills/gt/references/workflow-authoring.md` — Writing and validating `.gitea/workflows/*.yaml`.

## Prerequisites

- [`gt` (`gitea-cli`)](https://gitea.com/gitea/cli#installation) installed on `PATH`
- A Gitea 28+ instance with configured credentials (`gt auth login` or `GITEA_TOKEN` + `GITEA_CLI_HOST`)

## Attribution & License

Skill content is sourced from the official [`gitea/cli`](https://gitea.com/gitea/cli) repository (MIT License, Copyright (c) 2016 The Gitea Authors). See [LICENSE](LICENSE).
