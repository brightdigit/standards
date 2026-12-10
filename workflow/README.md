# Workflow

How we organize repositories on disk and move changes through Git. These rules apply to every BrightDigit repository, for people and for AI agents working on them.

## Repository layout: bare repo plus worktrees

Projects live as a bare-repository container with one folder per working branch, managed with [`git trees`](https://github.com/brightdigit/git-trees):

```
MyPackage/
├── trees-bare.git     # the bare repository
├── .git               # pointer to trees-bare.git
├── AGENTS.md
├── main/              # worktree for main
└── feature-x/         # worktree for feature/x (slashes become dashes)
```

**Rules**

- Clone with `git trees init <org>/<repo>`, never `git clone` or `gh repo clone`.
- Add a working branch with `git trees add <branch>`. To repair a folder that was created another way, use `git trees track <dir>`.
- Never create worktrees with raw `git worktree add`.
- Never `git checkout` or `git switch` to another branch inside an existing branch folder, including `git checkout -b` for a new branch. Every branch, new or existing, gets its own folder through `git trees add <branch>`. Each folder stays on the branch it was created for.
- Work inside the branch folder (`<repo>/<branch-slug>`). Git commands run from the container root fail with "must be run in a work tree".
- `git trees list` shows which branches have folders.

**Why:** a plain clone breaks the container layout, and mixing tools leaves worktrees the others cannot track. One layout means parallel work (several branches, or several agents) never shares a working directory.

**Cleanup:** remove empty branches and worktrees when work finishes, including ones left behind by agents.

## Branches and commits

- Create new branches from the latest `origin/main`, as a new worktree with `git trees add` (see above), never by checking out a branch in an existing folder.
- Push after committing. A commit that is not pushed is not finished work.
- Commits are SSH-signed. If signing fails, check that the key is loaded (`ssh-add -l`) before doing anything else.
- Keep each commit focused so the merge rules in [pull-requests.md](pull-requests.md) stay simple.

## Pull requests

See [pull-requests.md](pull-requests.md).

## Related

- [`../ci-release/`](../ci-release/README.md) for CI and release conventions
