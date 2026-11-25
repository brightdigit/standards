# Building and Testing Swift in CI

## The rule

Every BrightDigit project builds and tests its Swift packages in CI with [`brightdigit/swift-build@v1`](https://github.com/brightdigit/swift-build). Workflows do not call raw `swift build`, `swift test`, or `xcodebuild` steps for package builds.

- For a package that lives inside an app repository, set the action's `working-directory`.
- App workspace builds and archive, notarize, or release steps (Tuist, fastlane, `make build`) stay as they are, because they are not Swift package builds.

**Why:** one action means one place to fix platform quirks (Linux, macOS, Windows, Xcode), so every repository benefits when it changes.

## Adding or updating a workflow

Start from an existing BrightDigit workflow that already uses the action rather than writing one from scratch. *(A public template workflow still needs to be chosen; see the tracking issue.)*

## Pin runner versions

Name the runner image explicitly (for example `ubuntu-24.04`). Do not rely on what `ubuntu-latest` currently resolves to.

**Why:** the meaning of `latest` changes under you. A lint job once failed on a SwiftLint libxml2 error because the runner was assumed to be 24.04 when it was not.

## Toolchain with mise

- Run plain `mise install` so every tool pinned in `mise.toml` is installed, rather than installing tools one by one.
- In a new worktree, run `mise trust` first. Until the config is trusted, mise refuses to use it, and linting or tests fail for confusing reasons.
- Do not copy wrapper scripts from other projects unless asked.

## Verifying results

- Run shell pipelines with `set -o pipefail`, and never treat the exit code of a command piped into `tail` or `grep` as a test result.
- Do not truncate `xcodebuild` or `swift test` output with `head`. Write it to a log file and search that.

**Why:** a pipe reports the last command's status, so a failing test run can look like a pass, and truncated output hides the failures that matter.

## Documented exception

MistKit's `.github/workflows/swift-source-compat.yml` is deliberately different from the other workflows. It stays as it is and is skipped whenever CI is standardized across repositories. Do not convert it to `swift-build`.
