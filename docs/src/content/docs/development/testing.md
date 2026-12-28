---
title: Testing
description: Which tests run on a pull request, which ones on a schedule, and what happens when they fail.
---

`make test` runs all tests. In CI, the `Test Pytest` workflow chooses how many:

| Run | Tests | Python | Coverage |
|---|---|---|---|
| pull request into `devel`, push to `devel` | not marked `slow` | newest; the oldest only collects them | no |
| pull request into `main`, push to `main` | all | all | yes |
| scheduled run of `devel` | all, unless this commit already passed a scheduled run | all | yes |
| started by hand (Actions, Run workflow) | all | all | yes |

The tests run on all cores with pytest-xdist, so they must not depend on their order or share files.

## Slow tests

Mark a test that takes more than about five seconds, if faster ones cover the same code roughly:

```python
@pytest.mark.slow
def test_converges_in_3d(): ...
```

`uv run pytest --durations=20` lists the slowest tests, and `uv run pytest -m "not slow" -n auto` runs what a
pull request into `devel` does. To run everything on a branch before the merge, start the workflow by hand on it.

## Failures outside of pull requests

When the full tests of `devel` or the weekly pre-commit update fail, the workflow opens an issue with the label
`ci-failure` that links the failed jobs. Later failures are added as comments, and the next run that passes closes it.

A workflow of your own does the same with a last job that calls `shared_failure_issue.yml`; the comment at the top of that
file shows how.
