# changelog-app-test

This repository demonstrates the Fast Forward Changelog GitHub App on a public pull request. It has no GitHub Actions workflows.

## Try the check

1. Change this README on a branch and open a pull request without a changelog fragment.
2. Open the Changelog check on the pull request. A missing fragment should fail validation.
3. Commit a valid Markdown fragment under `.changelog/` on the same branch. The check should pass on the new commit.
4. Use **Re-run** on the latest check to request a fresh result without changing the commit.

The [central executor](https://github.com/php-fast-forward/changelog/actions/workflows/repository-app-check.yml) runs the published validator. The consumer only receives the check.
