# Pull Requests

## Opening

- Open PRs ready for review. Use a draft only when you mean to signal that the work is not ready.
- Work that spans several dependent branches is a **stack**, created with the [`gh stack`](https://github.com/github/gh-stack) extension. Never open dependent work as plain chained PRs or as independent PRs.
- Before changing the base of an existing PR, ask. That includes changes made by tooling such as `gh stack`.

**Why:** a stack keeps each PR small and reviewable while recording the order they must land in. Plain chained PRs lose that structure, and rebasing them by hand is error-prone.

## Merging

- Wait for every check to pass before merging. That includes checks started by your own most recent push.
- Merge strategy depends on the commit count:
  - **One commit:** rebase-merge.
  - **Several commits:** squash-merge.
- In a stack, merge from the bottom up. Before merging a base PR, retarget its child PRs so that deleting the base branch does not close them automatically.
- In private repositories, CI runs only on the top PR of a stack (skipped checks satisfy branch protection); see [top-of-stack gating](../ci-release/github-actions-cost.md#top-of-stack-gating).
- After merging a release branch, close the linked issues with a comment that names the merging PR.

**Why:** a single clean commit keeps its own history when rebased, while a multi-commit PR is usually easier to read as one squashed change. Merging while checks run risks landing a failure that your latest push introduced.

## Exceptions

If a rule here gets in your way, raise it in an issue instead of working around it, so the rule can be fixed or the exception recorded in [`../decisions/`](../decisions/).
