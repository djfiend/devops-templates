# Security policy

## Supported versions

Only the latest release (the newest `vX.Y.Z` tag) gets security fixes. Move an
adopting repo to it with `copier update --vcs-ref vX.Y.Z` for each answers file
(`devops-update` from [devops-workspace](https://github.com/djfiend/linux-devops-workspace)
does this for you).

## Reporting a vulnerability

Please report vulnerabilities privately, not in a public issue or pull request:
use **Report a vulnerability** on this repository's
[Security tab](https://github.com/djfiend/devops-templates/security/advisories/new)
(GitHub private vulnerability reporting).

Include the release tag (`_commit` in your `.copier-answers.*.yml`), the template and
answers you used, what happened, and what you expected. This is a single-maintainer
project maintained in spare time, so there is no response-time guarantee; you will
get an acknowledgement when the report is read.

## Scope

In scope: what the templates render into your repository, in particular code that
runs on your machine:

- the Claude Code guard hook (`.claude/hooks/main-checkout-guard.py`) and the
  permission rules in `.claude/settings.json`;
- the git hooks in `.githooks/`;
- the seeded `scripts/check.sh` gate and CI workflows of the `project` template,
  including their pinned tool versions and action SHAs.

The templates define no Copier tasks or migrations, so rendering them runs no code.
A bypass of the guard hook or git hooks by a tool they are documented not to cover
(shell writes, `--no-verify`, agents other than Claude Code; see
[the contract](docs/multi-agent-ready-contract.md) C10) is a known limit, not a
vulnerability. Issues in `wt` or the `devops-*` commands belong to
[djfiend/linux-devops-workspace](https://github.com/djfiend/linux-devops-workspace).
