# Contributing

This page expands on the short [Contributing section of the README](https://github.com/cj6320cj-k/hello-pr-practice#contributing).

## Workflow used in this repo

Every change in `hello-pr-practice` landed through its own small, focused
pull request instead of a direct commit to `main`. Each PR followed the same
steps:

1. **Sync `main`** — `git checkout main && git pull origin main`
2. **Branch** — one branch per change, named by type:
   - `fix/...` for bug fixes (e.g. `fix/greet-typo-and-test`)
   - `docs/...` for documentation (e.g. `docs/add-license`)
   - `test/...` for test-only changes (e.g. `test/add-edge-cases`)
   - `feat/...` for new functionality (e.g. `feat/greet-cli-arg`)
   - `ci/...` for CI/workflow changes (e.g. `ci/add-test-workflow`)
3. **Make one focused change** — a single typo fix, a single feature, a
   single doc update. Not several unrelated things in one branch.
4. **Verify locally** before pushing:
   ```bash
   python -m unittest test_greet.py -v
   ```
5. **Push and open a PR** — `git push -u origin <branch>` then
   `gh pr create` (or the "Compare & pull request" button on GitHub).
6. **Wait for CI** — the [test workflow](https://github.com/cj6320cj-k/hello-pr-practice/actions)
   runs automatically on the PR.
7. **Squash-merge** once CI passes, and delete the branch.

## Why so many small PRs?

Splitting work into single-purpose PRs (10 of them, in this repo's history)
makes each change easy to review, easy to revert on its own, and easy to
trace in `git log`/CI history — the same habits that matter on a real,
shared project.

See the [full pull request history](https://github.com/cj6320cj-k/hello-pr-practice/pulls?q=is%3Apr+is%3Aclosed)
for every PR that followed this process.
