# Changelog

All notable changes to this project are documented in this file and maintained manually. The
format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed

- `setup_project.sh` also renames the docs smoke paths (`api/app/...` in `docs.yml`), so the
  docs build of a new project no longer looks for the template's API pages.

### Added

- `shared_plan.yml` and `shared_pytest.yml`: a pull request into `devel` runs the tests that are not marked `slow`, on the
  newest Python and all cores of the runner (pytest-xdist); a pull request into `main` and the scheduled run of `devel` run
  all of them on every Python, with coverage. A scheduled run of a commit that already passed one does nothing.
- `shared_failure_issue.yml`: one open issue per workflow that fails outside of pull requests, closed when it passes again.
  The tests and the pre-commit autoupdate use it.
- `shared_static_analysis.yml`, called by every repo: each pre-commit hook runs in a job named after
  it, at the version pinned in `.pre-commit-config.yaml`, next to pyright, ty and the README check.
- `shared_pre_commit_autoupdate.yml`: the other repos take the hooks from the template, so their
  versions stay the same.
- `git-template/`: an optional global pre-commit hook, a copy of the one in max-models/todo.
- Opt-in scope-profiler regions, as in plasmacoll, wellbalanced and patchwork: `_profiling.py`
  with the package's tag (`template_python`, renamed by `setup_project.sh`), registered on
  import, and an example region on `main`. Off unless the application enables the tag (e.g.
  `scope_profiler.setup(enable_tags=["template_python"])`). Adds the `scope-profiler>=0.7.5`
  dependency.
- `PyPI dependencies` workflow and `scripts/check_pypi_dependencies.py`: on every pull request to
  `main`, fail if a dependency is a direct reference (`name @ git+https://...`), is not on PyPI, or
  has a version range that no release satisfies, instead of failing the release after the merge.

### Changed

- `__version__` is read from the installed package metadata (`importlib.metadata`), not hardcoded,
  so it can no longer disagree with `pyproject.toml` (a hardcoded one went stale in releases).

## [0.1.0] - 2026-10-05

### Added

- Package layout with a console entry point and pytest tests.
- Astro + Starlight documentation site with executed tutorials and a generated API reference.
- GitHub Actions for tests, ruff, pyright, tutorials, documentation and PyPI publishing.
