# php-ianf-strict-template

A [copier](https://copier.readthedocs.io) template for a PHP project that starts on [php-ianf-strict-baseline](https://github.com/ianflanagan1/php-ianf-strict-baseline) and passes its own `devbox run -- task check` from the first commit. It is the PHP counterpart of [ts-ianf-strict-template](https://github.com/ianflanagan1/ts-ianf-strict-template) and [go-ianf-strict-template](https://github.com/ianflanagan1/go-ianf-strict-template).

```sh
copier copy --trust gh:ianflanagan1/php-ianf-strict-template my-project
```

`--trust` lets copier run the template's one task, `composer install` inside the new project's devbox, which writes the lockfile that `devbox run -- task setup` installs from.

## What a project gets

- [php-preset-ianf-strict-2](https://github.com/ianflanagan1/php-preset-ianf-strict-2) in `require-dev`, which pins PHPStan, deptrac, Pint, PHPUnit, Rector, Infection and php-ianf-strict-baseline, and holds their settings: the project has none of its own
- a `devbox.json` that includes the preset's `plugin.json`, which pins PHP, Composer, pcov, go-task and coupled
- a `Taskfile.yml` whose tasks run the preset's: `pre-commit`, which a git pre-commit hook in `.githooks/` runs, `check` for CI, and `fix`, `fix:check`, `lint`, `analyze`, `test:unit`, `test:all` and `test:mutation`
- `.agent-worktrees.toml`, so parallel Claude Code sessions can each work in a slot of the agent worktree pool
- the Composer name `ianflanagan1/<name>` and the root namespace `IanFlanagan\<Name>\` on `src/`, from the project name
- an entrypoint in `bin/<name>`, empty `src/` and `tests/`, and a GitHub Actions workflow that runs `devbox run -- task check`
- a `.gitignore` with `/cache/`, where the tools keep their caches
- a `CLAUDE.md` to fill in
- `.config/ianf-repo-tools.toml` with the integration mode you choose (`direct`, `pr-rebase` or `pr-merge`), which [repo-list and repo-fix](https://github.com/ianflanagan1/repo-tools) read; there's no default

The preset isn't published yet, so a project names its checkout, `$HOME/projects/php/presets/php-preset-ianf-strict-2`, in a Composer path repository, and the workflow can't pass in CI until it is. php-ianf-strict-baseline and rector-name-all-arguments have no releases yet, so a project requires their `dev-main` from GitHub, and `composer.lock` pins the commit.

## Keeping a project current

```sh
copier update --trust
```

merges what changed in the template since the project was made (it reads `.copier-answers.yml`), leaving conflicts to resolve as with a git merge.

## Development

```sh
devbox run -- task setup   # once after cloning: turn on the git pre-commit hook
devbox run -- task check   # generate a project, install it and run its own check
```

Before each commit the hook runs `task pre-commit`, which generates a project from the template without installing it and checks what it declares, in about a second. Stage everything first (`git add -A`): the hook refuses a commit that leaves changes unstaged or files untracked. `task check`, which CI runs, also installs the generated project and runs its own `check`, which takes about half a minute.

`devbox run -- task check BASELINE=/path/to/php-ianf-strict-baseline` installs php-ianf-strict-baseline from a local checkout, to try changes that aren't pushed yet.

To run parallel Claude Code sessions, each in its own worktree, start each with `task agent:start` from the repository root. That needs the agent-worktrees repository checked out at `~/projects/go/agent-worktrees`; the other tasks work without it.
