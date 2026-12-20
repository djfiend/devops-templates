# Changelog

What each release changes for repositories that use the templates. Versions are
git tags (`vX.Y.Z`, PEP 440).

## v1.5.0 — 2026-12-20

Minor release: a new question with a default, so repos that are not the
maintainer's can render the templates as their own. Nothing changes for existing
repos: the answer only reaches the seeded `AGENTS.md`, which `copier update`
never touches; an update just records `owner: Josh` in the answers file.
The tag goes on the merge of the PR that dated this entry (annotated).

- **New question `owner`** (both templates, default `Josh`): who the repo's agents
  answer to. The seeded `AGENTS.md` names this person where it used to say "Josh":
  whose messages carry authority, who merges (or starts the integrator), whose
  decisions go under the handoff's `open-questions`, and who initiates cleanup.
  The merge and cleanup lines repeat the name instead of "he", so they read right
  for any owner; with the default the only difference from v1.4.0 is that wording.
  Pass `-d owner=<name>` to Copier (or answer the prompt).
- **Docs** (no rendered change): `SECURITY.md` (private vulnerability reporting),
  README and `docs/operations.md` updated now that the repo and the
  devops-workspace toolkit are public; the contract no longer links into the
  maintainer's private library.

## v1.4.0 — 2026-12-17

Minor release: a new Claude Code permission rule in the `contract` layer (phase 2
WS B, decision B-D5), plus the setup-uv bump in the scaffold CI. Adopting repos
get the rule with `copier update` of the `contract` layer; devops-workspace
`v5.3.0` pins this release. This entry was dated after the release: the tag
(`cab3b12`, PR #14 merge) went out with these notes still under "Unreleased",
and it is a lightweight tag where earlier tags are annotated. Published tags are
not replaced, so both stay as they are.

- **Claude Code permissions** (`contract`, managed `.claude/settings.json`):
  `Bash(wt land:*)` joins the `ask` rules. `wt land` (devops-workspace, phase 2
  WS B) pushes the branch and merges its pull request inside one command, where the
  `git push` and `git merge` rules can't see it, so Claude Code now asks before
  every run. Adopting repos get it with `copier update` of the `contract` layer.
- **Seeded `AGENTS.md`** (`project`, new projects only): `wt land` is listed under
  Worktrees and under "Ask first".

- **Scaffold CI** (`project/.github/workflows/check.yml.jinja`, every type):
  `astral-sh/setup-uv` v10.3.3 → v10.4.0, together with this repo's own CI, so
  gate step 10 passes (replaces Dependabot PR #12). New projects get it. The CI
  workflow is seeded, so existing projects keep their copy and their own Dependabot
  proposes the same bump. v10.4.0 adds an opt-in `require-checksums` input (off by
  default) and fixes partial PEP 440 `version` specifiers; the templates pin an
  exact uv version, so behaviour is unchanged.

## v1.3.0 — 2026-11-26

Minor release: new managed files and a CI job, each inactive until the adopting
repo sets it up. Contract v1.2 (phase 2 WS C: tool-neutral enforcement;
decisions P2-D1 and C-D1..C-D6). Adopting repos need `copier update` of the `contract` layer, the
local git config below, the `check` CI job, and then a ruleset on `main`.

- **Git hooks for every tool** (`contract`, new managed files):
  `.githooks/pre-commit` and `.githooks/pre-merge-commit` refuse a commit or merge
  commit in the main checkout, whichever tool makes it; linked worktrees, a repo
  with no commits yet and `REPO_ALLOW_MAIN_EDIT=1` are allowed. They act only once
  the clone runs `git config core.hooksPath .githooks` (devops-workspace's
  `devops-new` and `devops-update` will set it, with `merge.ff=false` and
  `pull.ff=only`). Ten unit tests in `.githooks/tests/` make real commits and
  merges in throwaway repos; run them in your gate.
- **Required check `check`** (`project` CI template, every type): an aggregate job
  that passes only when every `gate` job passed, so a ruleset can require one
  stable name whatever the matrix. The CI workflow is seeded: existing projects
  add the same job by hand (see this repo's `.github/workflows/check.yml`).
- **Contract v1.2** (`docs/multi-agent-ready-contract.md`): C2.3 integrates through
  a pull request with a merge commit; new C2.5 (local `merge.ff`/`pull.ff`), C10.3
  (the git hooks, MUST) and C10.4 (GitHub ruleset on the base branch, MUST).
- **Seeded `AGENTS.md`** (new repos only): the merging rule and the enforcement
  table describe the git hooks and the ruleset.
- **This repo:** its own `.githooks/` (rendered from `contract`), the `check` job in
  its CI, gate step 7 runs both hook suites, render tests cover the hooks and
  their execute bits, and the scaffold gates set the local config like
  `devops-new`.

## v1.2.3 — 2026-11-26

Patch release: the python stub fix (PR #7, merge `b01e645`). The `contract`
layer's rendered files are unchanged. Its tag message ("git hooks refuse
main-checkout commits for every tool") describes v1.3.0: the tag was placed on
`b01e645` before the git-hooks merge, and published tags are not replaced, so
the hooks ship in v1.3.0.

- **Python stubs work in an existing package** (backlog item 17). `src/<package>/__main__.py`
  and `tests/test_smoke.py` no longer import `__version__` from the package's
  `__init__.py`. `__main__.py` reads the version from the installed distribution
  itself (`package_version()`, `0.0.0` for a source tree that was never installed),
  and the smoke test uses that. Before, adopting the `python` layer into a package
  whose `__init__.py` has no `__version__` kept that `__init__.py` (it is seeded) but
  added stubs that failed pytest. All three files are still seeded, so existing
  projects keep their copies. New render test:
  `test_python_stubs_work_in_an_adopted_package`.

## v1.2.2 — 2026-11-12

Patch release for scaffold CI action pins. No new answers or dependencies; the
`contract` layer's rendered files are unchanged.

- **Scaffold CI** (`project/.github/workflows/check.yml.jinja`, every type):
  `astral-sh/setup-uv` v10.3.0 → v10.3.3, the pin this repo's CI got from Dependabot
  on 2026-11-01. New projects get it. The CI workflow is seeded, so existing
  projects keep their copy: their own Dependabot (`.github/dependabot.yml`, seeded
  with every project) proposes the same bump.
- **This repo's gate:** new step 10, `scripts/check_action_pins.py`. Every action the
  scaffold CI templates use must be SHA-pinned with a version comment exactly as in
  `.github/workflows/`, and must be used there, so Dependabot covers it. A Dependabot
  PR now fails the gate until the template carries the same pin, instead of relying
  on a manual step. 14 unit tests in `tests/test_action_pins.py`.

## v1.2.1 — 2026-10-29

Patch release for Python project-name validation. No new answers or dependencies;
the `contract` layer's rendered files are unchanged. Existing valid projects need
no file changes. This validation prevents new invalid scaffolds; it does not repair
an existing project whose Python package was named after a hard keyword.

- Python projects reject repository names that are hard Python keywords, such as
  `class`, before rendering unusable imports. The project type is asked before
  the repository name so validation also works interactively. Hyphenated names
  such as `class-app`, soft keywords (`match`, `case`, `type`), other project types
  and the contract layer keep their existing naming behavior. No new answers or
  template dependencies are introduced.

## v1.2.0 — 2026-10-27

Contract v1.1 and an offline gate mode (owner decisions 2026-10-24 and
2026-10-27). The `contract` template's rendered files are unchanged: `copier
update` on an existing adopter changes only `_commit`.

- **Contract v1.1:** C5.2 now reads "the gate runs the same way locally and in CI
  and needs no secrets. Network is used only to fetch pinned, versioned inputs;
  every check runs against local files" (v1.0 forbade the network, which neither
  code gate met). New C5.4 (SHOULD): once its inputs are cached the gate runs
  offline with `--offline`, naming any step it skips; CI never runs offline. Every
  repo that met v1.0 meets v1.1's MUSTs.
- **Seeded project gate** (`project/scripts/check.sh.jinja`, every type):
  `--offline` exports `UV_OFFLINE=1`, so uv and uvx run from their cache and a
  missing tool fails instead of downloading. `--offline --strict` exits 2. ansible:
  ansible-lint gets `--offline` (no `requirements.yml` install, no schema refresh).
  terraform: `validate` skips `init` when `.terraform/` exists, and is a SKIP with
  the reason when locked providers are not installed yet; tflint skips `--init`. The
  banner says `(offline)`. New projects get it; existing projects keep their seeded
  gate, so copy the argument handling from the template by hand if you want it.
- **This repo's gate:** `scripts/check.sh --offline` and `scripts/scaffold-gates.sh
  --offline` (same rules; passed on to every scaffold gate). Render tests cover the
  `--strict`/`--offline` refusal and an offline run of a rendered gate.
- Seeded project `README.md` mentions `--offline`. Seeded `AGENTS.md` unchanged.

## v1.1.1 — 2026-10-23

Wording fix (library audit 2026-10-19, the guard and CI findings). No managed
file changes: `copier update` on an existing adopter changes only `_commit`.

- Seeded `AGENTS.md` (`includes/agents.md.jinja`, both templates): the guard-hook
  bullet now says what the hook does. It blocks main-checkout edits (except
  `wt.mainEditAllow`) and edits from one linked worktree into another. A
  main-checkout session may edit linked worktrees on purpose and gains no
  ownership. A new note under the enforcement table says CI checks only the
  gate; scope, ownership, attribution, handoffs and approvals are checked in
  review. New projects get this text. Existing projects keep their seeded copy,
  so update it by hand if you want it.
- Contract C10.1 and C10.2 corrected the same way (editorial; no requirement
  changed, still v1.0). README file table and this repo's `AGENTS.md` aligned.
- Guard hook code and tests unchanged.

## v1.1.0 — 2026-10-17

New `project` template (adoption phase 6). The `contract` template's rendered files
are unchanged: `copier update` on an existing adopter changes only `_commit`.

- **`project` template** with a `project_type` choice — python, bash, generic,
  ansible, docker, terraform — carried over from devops-workspace's in-code
  templates and brought up to standard. Apply it first, then `contract` on top.
  - Every type: README, CHANGELOG, `.editorconfig`, `.gitignore` (type rules +
    the contract's agent ignores), a seeded `AGENTS.md` with every C1.2 section and
    the type's commands, `.github/copilot-instructions.md` and `.clinerules`
    redirects, Dependabot, and a real gate: `scripts/check.sh` (pinned tools via
    uvx; a missing binary is a SKIP, `--strict` fails it) run by a SHA-pinned CI
    workflow with `--strict`.
  - python: hatchling `src/<package>/` layout with a console script, uv dependency
    groups + `uv.lock`, ruff, pytest, build check. bash: shellcheck, shfmt, bats.
    ansible: production-profile ansible-lint, yamllint, syntax check; `group_vars`
    moved under `inventory/` (where Ansible loads it). docker: digest-pinned base,
    numeric non-root user, `compose.yaml`, hadolint. terraform: `versions.tf`,
    tflint, `.terraform.lock.hcl` committed, only `*.tfvars.example` tracked.
  - Questions: `project_type`, `python_min` (python, docker); `repo_name` (now
    kebab-case-validated for projects) and `repo_description` are shared with
    `contract`. The contract-only questions are no longer asked for `project`.
  - Seeded vs managed: the docs, gate, CI and example code are seeded (`copier
    update` never touches them); tool config (`.editorconfig`, `ruff.toml`,
    `.yamllint`, `.tflint.hcl`, `pyproject.toml`, …) is managed.
- `includes/`: the seeded `AGENTS.md` body is one shared partial for both
  templates (the contract render is byte-identical to v1.0.0).
- `_skip_if_exists` entries are rendered per template, so the project template's
  seeded paths never apply to `contract`.
- Gate: render tests for every type, layered project + contract, update round
  trips; new step 9 `scripts/scaffold-gates.sh` runs each scaffold's own gate.
  CI installs bats, terraform and tflint and runs the gate with `--strict`.
- Repository is MIT-licensed (no change to rendered files).
- Contract: new C3.7 (sandboxed environments: git-only folder-delete permission, never cleanup approval; library audit finding 4); C10.2 names CI as the enforcement for every tool; C3.3 spells out the release-then-add handoff (finding 2). Docs only — no change to rendered files.

## v1.0.0 — 2026-10-15

First release (adoption phase 5).

- `contract` template: `.wtconfig`, `.claude/settings.json` (allow/ask/deny
  baseline: `git add .` denied, `wt rm` asks — readiness check 2026-10-14,
  finding 7), the main-checkout guard hook + tests, `.gemini/settings.json`;
  seeds `AGENTS.md`, `CLAUDE.md`, `.gitignore`.
- Guard hook decides from the **target** file's checkout, not the session's:
  a worker can no longer edit the main checkout by absolute or relative path,
  through a symlink, or in another worker's worktree (library audit
  2026-10-14, finding 1).
- `docs/multi-agent-ready-contract.md` v1.0 (moved from the library).
