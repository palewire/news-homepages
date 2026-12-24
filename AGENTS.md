# Working on news-homepages

Instructions for coding assistants and humans.

## Setup

- `make bootstrap` sets up a checkout or worktree: it installs the locked
  dependencies, the Playwright browser, and links `.claude/skills` to
  `.github/skills`. `make install` does the older install, with pre-commit hooks.
- Use Python 3.13. Spacy has no wheels for 3.14 yet.

## Before opening a pull request

Run `make verify`. It runs `make check` (whitespace, Ruff, ty, Deptry,
Zizmor, the suppression check and the tests) and then a strict build of the
docs site, which is slow because it renders every site page.
Use `make format` to fix formatting and simple lint problems automatically.

Never add a `# noqa` or `# ty: ignore` just to pass a check. Write the reason
after the rule. If one is truly needed, update the baseline with
`uv run python scripts/check_suppression_inventory.py --write-baseline --allow-growth`
in the same pull request.

## Worktrees

Branch from `origin/main`, never local `main`:
`git fetch origin main && git worktree add -b my-branch ../news-homepages-my-branch origin/main`,
then run `make bootstrap`. Never use `git stash`. `make prune-worktrees` lists
finished worktrees.

## Safety

Merging to `main` only runs CI. The nightly "Update website" workflow
(`site.yml`) publishes the live site to homepages.news, and a tag starts a PyPI
release. Do not dispatch workflows, tag, release, or edit `site.yml` without
approval.

## Known limits

- Playwright is capped below 1.57 in `pyproject.toml`. Newer versions removed
  `page.accessibility`, which `newshomepages/accessibility.py` relies on.
  Do not accept Dependabot bumps past the cap without rewriting that code.
- The CI workflows pin `ubuntu-24.04`. Spacy and Playwright do not support
  the newer `ubuntu-latest` image yet.

## Shipping changes

- Work on a branch, open a pull request, and let CI run. Ignore the Snyk and
  WIP checks. They are not meaningful.
- Dependabot opens one grouped pull request per ecosystem each month.
