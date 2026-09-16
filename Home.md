# hello-pr-practice wiki

[![test](https://github.com/cj6320cj-k/hello-pr-practice/actions/workflows/test.yml/badge.svg)](https://github.com/cj6320cj-k/hello-pr-practice/actions/workflows/test.yml)

Welcome! This wiki accompanies the [hello-pr-practice](https://github.com/cj6320cj-k/hello-pr-practice)
repository, a tiny sandbox for practicing the Git/GitHub pull request workflow.

## What's in the repo

- `greet.py` — prints a greeting; accepts an optional name argument.
- `test_greet.py` — unit tests for `greet()`, including edge cases.
- `.github/workflows/test.yml` — CI that runs the tests on every push and pull request.

## How this repo was built

Every change here landed through its own small pull request instead of direct
commits to `main`:

1. Fix a typo and add a missing test
2. Add a "PRs welcome" badge
3. Add an MIT license
4. Add a CI workflow and a live test-status badge
5. Add a usage screenshot
6. Add a Contributing section
7. Add edge-case tests
8. Support a CLI argument in `greet.py`
9. Update the usage screenshot to match the new behavior
10. Polish the README wording

See the [full pull request history](https://github.com/cj6320cj-k/hello-pr-practice/pulls?q=is%3Apr+is%3Aclosed).

## Contributing

See the [Contributing section of the README](https://github.com/cj6320cj-k/hello-pr-practice#contributing)
for the branch → commit → push → PR workflow this repo is meant to practice.
