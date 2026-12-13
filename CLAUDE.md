# php-ianf-strict-template

A copier template (`copier.yml`, `template/`) for a PHP project on php-preset-ianf-strict-2. The template's files are checked in the project it makes, not here.

## Checks

The git pre-commit hook, `.githooks/pre-commit`, which `task setup` turns on, runs `task pre-commit`. That task refuses to run while the working tree has unstaged changes or untracked files, so commit with `git add -A && git commit -m "…"`. No Claude Code hook checks this project: static-checks leaves alone a project with a `pre-commit` task.

Run each as `devbox run -- task <name>`:

| Task | Runs |
|---|---|
| `fix`, `fix:check`, `lint`, `analyze` | Nothing: the template has no code of its own |
| `test:unit` | Generates a project without installing it, and checks what it declares (its integration mode and root namespace) |
| `test:all` (alias `test`) | The same, then installs the project and runs its own `check`; `BASELINE=<checkout>` installs php-ianf-strict-baseline from a local checkout |
| `pre-commit` | Refuses unless everything is staged, then `fix`, `lint`, `analyze`, `test:unit`, then `git add -A`; the hook and `task agent:land` run it |
| `check` | `fix:check`, `lint`, `analyze`, `test:all`; for CI |

A change to `template/` is checked only by `check`, since `pre-commit` doesn't install the project it makes: run `devbox run -- task check` before committing one.

Parallel agent sessions each work in a slot of the agent worktree pool (`task agent:start`; see `~/projects/agent-worktrees/README.md`), configured by `.agent-worktrees.toml`. A slot is at `~/agent-worktrees/php/php-ianf-strict-template/slot-NN`, so a path to anything outside the repository must not be relative.

@~/projects/agent-worktrees/AGENT.md
