# devops-templates

[Copier](https://copier.readthedocs.io/) templates for repositories that several
coding agents work in. Built for the maintainer's own repos; set `owner` to the
person your repo's agents answer to.
One repository, several templates: the `template` question picks the
subdirectory that is rendered, and each template keeps its own answers file
(`.copier-answers.<template>.yml`), so templates layer on one repo.

| Template | What it renders | Status |
|---|---|---|
| `contract` | The **multi-agent contract layer** — what a repo needs so several agents can work in it safely ([the contract](docs/multi-agent-ready-contract.md)) | v1 |
| `project` | A **new project** of one of six types — python, bash, generic, ansible, docker, terraform — with a real gate and CI. Layer `contract` on top | v1.1 |

How the templates are maintained, released and consumed (with workflow charts):
[docs/operations.md](docs/operations.md).

## Prerequisites

- `git` and [`uv`](https://docs.astral.sh/uv/)
- Copier, installed as a uv tool:

  ```bash
  uv tool install copier
  ```

- `wt` from [`devops-workspace`](https://github.com/djfiend/linux-devops-workspace) (v4.0.1 or later) to check the result with `wt doctor`

## The `contract` template

### What it manages

| File | Kind | Notes |
|---|---|---|
| `.wtconfig` | managed | `wt.base`, `wt.gate`, `wt.staleDays`, `wt.mainEditAllow` — from your answers |
| `.claude/settings.json` | managed | Claude Code allow/ask/deny baseline + the guard hook; the gate and `extra_allow` become allow rules |
| `.claude/hooks/main-checkout-guard.py` | managed | Judges each edit by the *target* file's checkout: blocks the main checkout (except `wt.mainEditAllow`) and edits from one linked worktree into another. A main-checkout session may edit linked worktrees (deliberate); shell writes are not seen |
| `.claude/hooks/tests/` | managed | The hook's unit tests (run them in your gate) |
| `.githooks/pre-commit`, `.githooks/pre-merge-commit` | managed | Git hooks for every tool: refuse a commit or merge commit in the main checkout; allow linked worktrees, a repo with no commits yet, and `REPO_ALLOW_MAIN_EDIT=1`. Active only once the clone sets `core.hooksPath` (below) |
| `.githooks/tests/` | managed | The git hooks' unit tests (run them in your gate) |
| `.gemini/settings.json` | managed | Gemini CLI reads `AGENTS.md` |
| `AGENTS.md` | seeded | Written only if absent: every section `wt doctor` requires, with TODOs |
| `CLAUDE.md` | seeded | Written only if absent: `@AGENTS.md` |
| `.gitignore` | seeded | Written only if absent: `.worktrees/`, `.claude/settings.local.json` |
| `.copier-answers.contract.yml` | Copier | Template source, version and answers — commit it, never edit it |

**Managed** files change with `copier update`; edit them here, not in the
adopting repo (a local edit survives an update as a three-way merge, but it
is drift). **Seeded** files belong to the repo after the first copy; `wt doctor`
checks they still meet the contract.

### Questions

| Question | Default | Becomes |
|---|---|---|
| `repo_name` | the directory name | seeded `AGENTS.md` |
| `repo_description` | empty (TODO) | seeded `AGENTS.md` § What this repo is |
| `owner` | `Josh` | seeded `AGENTS.md`: whose messages carry authority, who merges, who approves cleanup |
| `base` | `main` | `wt.base` |
| `gate` | `scripts/check.sh` | `wt.gate`, an allow rule, `AGENTS.md` § Commands |
| `gate_allow` | the gate up to its first option | allow rule `Bash(<gate_allow>:*)` |
| `stale_days` | `7` | `wt.staleDays` |
| `main_edit_allow` | `[]` | `wt.mainEditAllow` (one per entry) |
| `extra_allow` | `[]` | one allow rule `Bash(<entry>:*)` each — read-only commands only |

### Apply it to a repo

Run each command on its own, from a worktree on a topic branch
(`wt new chore/adopt-contract`), with a clean tree. Pick the latest release tag
for `vX.Y.Z`. Pass the repository's name: the default is the folder's name,
which in a worktree is the branch slug.

```bash
copier copy --vcs-ref vX.Y.Z -d template=contract -d repo_name=<repo> https://github.com/djfiend/devops-templates.git .
```

Copier asks the questions above. Then review what changed:

```bash
git status
```

```bash
git diff
```

For each existing file that differs from the template, Copier reports a
`conflict` and asks whether to overwrite it (seeded files are never touched).
For a repo that already had contract files, answer yes for **managed** files —
that is the point — or, non-interactively, add `--overwrite` to the command
above; git still has the old versions, so review every change in `git diff`
and carry anything repo-specific into the answers. Fill in any `TODO` in a
newly seeded `AGENTS.md`. Commit the rendered files together with `.copier-answers.contract.yml`. Then
turn on the git hooks and the no-fast-forward merge settings. Git config is not
versioned, so every clone needs this once (`devops-new` and `devops-update` do it
for you):

```bash
git config core.hooksPath .githooks && git config merge.ff false && git config pull.ff only
```

Open a pull request and merge it with a merge commit. `wt doctor` checks the
main checkout, so run it there after the merge and expect `0 failed`. From now
on the main checkout refuses commits: changes go through a worktree and a pull
request (contract C2.3).

### Update to a newer release

With a clean tree:

```bash
copier update --answers-file .copier-answers.contract.yml
```

Copier re-renders the old version from the answers file, computes what the
template changed between the two versions, and applies only that to the repo.
Review `git diff`, run the gate, commit. Updating from before `v1.3.0` also
needs the `git config` line above in each clone (`devops-update` sets it).

### Change an answer

```bash
copier update --answers-file .copier-answers.contract.yml --vcs-ref=:current: -d stale_days=14
```

`--vcs-ref=:current:` keeps the template version; only the answer changes.

## The `project` template

A new repository's starting point. Apply `project` first, then `contract` on
top: the project seeds the type-specific `AGENTS.md` and `.gitignore`, and the
contract adds `.wtconfig`, `.claude/`, `.gemini/` and `CLAUDE.md`. Each keeps
its own answers file. `devops-new` (devops-workspace v5) runs both, then
initialises git; by hand, from an empty directory:

```bash
copier copy --vcs-ref vX.Y.Z -d template=project -d project_type=python https://github.com/djfiend/devops-templates.git my-tool
```

```bash
copier copy --vcs-ref vX.Y.Z -d template=contract https://github.com/djfiend/devops-templates.git my-tool
```

### Questions

| Question | Default | Becomes |
|---|---|---|
| `project_type` | `generic` | which files render (table below) |
| `repo_name` | the directory name; must be kebab-case | README, AGENTS, package / image / tfvars names |
| `repo_description` | empty (TODO) | README, AGENTS § What this repo is, `pyproject.toml` |
| `python_min` (python, docker) | `3.10` | `requires-python`, ruff `target-version`, CI matrix floor |
| `owner` | `Josh` | AGENTS: whose messages carry authority, who merges, who approves cleanup |
| `base`, `stale_days` | `main`, `7` | CI branch filter; AGENTS § Multi-agent operation |

Python projects derive the package import name by replacing hyphens with
underscores. Hard Python keywords are rejected before files render: for example,
`class` would generate the invalid statement `from class.__main__ import main`.
Use `class-app` (import name `class_app`) instead. Soft keywords such as `match`,
`case` and `type` remain valid. The project type is asked before the repository
name so interactive answers receive the same validation as supplied answers.
Other project types and the contract layer do not apply the Python keyword rule.

### What each type renders

Every type gets `README.md`, `CHANGELOG.md`, `AGENTS.md`, `.gitignore`,
`.editorconfig`, `.github/copilot-instructions.md`, `.clinerules`,
`.github/dependabot.yml`, `.github/workflows/check.yml` and `scripts/check.sh`.

| Type | Files | Gate steps (plus shellcheck and actionlint) |
|---|---|---|
| python | `pyproject.toml` (hatchling, dev dependency group), `src/<package>/` with a console script, `tests/test_smoke.py`, `ruff.toml`, `.vscode/settings.json` | `uv lock --check`, ruff check + format, pytest, `uv build` |
| bash | `scripts/main.sh`, `scripts/lib.sh`, `tests/main.bats` | shfmt, bats |
| generic | — | — |
| ansible | `ansible.cfg`, `requirements.yml`, `inventory/hosts.yml`, `inventory/group_vars/all.yml`, `playbooks/site.yml`, `roles/`, `.ansible-lint`, `.yamllint` | yamllint, ansible-lint (production profile), `--syntax-check` |
| docker | `Dockerfile` (digest-pinned base, non-root), `compose.yaml`, `.dockerignore`, `.env.example`, `src/main.py`, `requirements.txt`, `ruff.toml` | hadolint, `docker compose config`, ruff check + format |
| terraform | `versions.tf`, `main.tf`, `variables.tf`, `outputs.tf`, `environments/<env>/terraform.tfvars.example`, `.tflint.hcl` | `terraform fmt`, `init -backend=false` + `validate`, tflint |

The gate pins every tool. PyPI-packaged tools run through `uvx`; bats, docker,
terraform and tflint must be on `PATH`, and a missing one is reported as
**SKIP** with an install hint. `scripts/check.sh --strict` (what CI runs, with
those tools installed) turns a skip into a failure. A python scaffold needs a
committed `uv.lock` (`uv lock`) before its gate passes. Online, a gate fetches only
pinned tools and dependencies; once they are cached, `scripts/check.sh --offline`
runs it with no network (`UV_OFFLINE=1`), and a step that can't run offline is a
SKIP that says why (contract C5.2, C5.4). `--offline` and `--strict` don't combine.

### Seeded and managed

Seeded (yours after the first copy; `copier update` never touches them):
`README.md`, `CHANGELOG.md`, `AGENTS.md`, `.gitignore`, `scripts/`,
`.github/workflows/`, and the example code and content (`src/`, `tests/`,
playbooks and inventory, `*.tf`, `environments/`, `Dockerfile`, `compose.yaml`,
`.env.example`, `requirements.*`). Managed (an update applies template changes
as a three-way merge): the tool configuration — `.editorconfig`, `ruff.toml`,
`pyproject.toml`, `.yamllint`, `.ansible-lint`, `ansible.cfg`, `.tflint.hcl`,
`.dockerignore`, `.vscode/settings.json`, Dependabot and the agent redirects.

Update both layers with `devops-update`, or one at a time:

```bash
copier update --answers-file .copier-answers.project.yml
```

```bash
copier update --answers-file .copier-answers.contract.yml
```

## Working on the templates

This repository follows its own contract (`AGENTS.md`); its root `.claude/`,
`.gemini/` and `.wtconfig` are an application of `contract/`. The gate is
`scripts/check.sh` (CI runs it with `--strict` on Python 3.10 and 3.14;
`--offline` runs it from a warm uv cache). It
renders every template into throwaway repos, runs `copier update` round trips
between two tags, and scaffolds every project type to run that scaffold's own
gate (`scripts/scaffold-gates.sh`), so every change is tested the way adopting
repos receive it. Shared Jinja partials live in `includes/`.

Releases are PEP 440 git tags `vX.Y.Z` on `main` (patch: fix, no answer
changes; minor: something new with a default; major: adopting repos must act).
`CHANGELOG.md` lists what each release changes for adopting repos.

## Security

Report vulnerabilities privately; see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE). Files rendered into your repository by a template are yours.
