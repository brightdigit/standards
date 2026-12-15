# GitHub Actions Storage and Compute

These rules keep private repositories within GitHub's free monthly storage and compute allowances (500 MB of Actions storage and 2,000 standard Linux minutes) while also reducing CI noise on public repositories.

## Artifact retention

Set `retention-days: 1` for all non-release workflow artifacts — including PR builds, internal archives, and failure build logs. Reserve longer retention (`14`–`30` days) strictly for release builds produced on `main` (for example TestFlight or public distribution builds).

**Why:** GitHub meters `Actions storage` hourly in GB-hours across private repositories. Uploading a 10–15 MB app archive on every PR with 14–30 day retention quickly crosses 500 MB across a handful of active repositories.

```yaml
- name: Upload archive
  uses: actions/upload-artifact@v7
  with:
    name: App-${{ steps.version.outputs.marketing }}-${{ steps.version.outputs.build }}-run${{ github.run_number }}
    path: build/*.zip
    retention-days: ${{ github.ref == 'refs/heads/main' && 30 || 1 }}

- name: Upload build logs
  if: failure()
  uses: actions/upload-artifact@v7
  with:
    name: build-logs-run${{ github.run_number }}
    path: build/logs/*.log
    retention-days: 1
```

Set a short default artifact retention limit at the organization level (**Settings → Actions → General → Artifact and log retention**) as a safety net for repositories that omit `retention-days`.

## Runner selection

- **Reserve self-hosted macOS runners strictly for macOS/Xcode work** (Apple platform builds, simulators, signing, and archiving). Do not offload OS-agnostic orchestration or review jobs onto self-hosted Macs.
- **Use `runs-on: ubuntu-slim`** for lightweight Linux jobs that do not specify a `container:` and finish well within 15 minutes — including matrix configuration (`configure`), channel decision jobs, version checks, non-container lint jobs, scheduled checks, and automated PR code review.
- **Keep standard Ubuntu VM runners** (pinned per [swift-build.md](swift-build.md), or `ubuntu-latest` where required) for jobs that run inside a `container:` (such as Swift toolchains) or may exceed `ubuntu-slim`'s 15-minute job limit (such as interactive `@claude` sessions).

**Why:** `ubuntu-slim` is a 1-vCPU container runner billed at one-third the rate of a standard 2-core Linux runner (`$0.002/min` vs `$0.006/min`, drawing from included minutes at 0.33×). GitHub rounds every hosted job up to a full minute, so 5-second wrapper jobs on standard runners add up quickly.

## Single Ubuntu distribution

Build and test Swift packages on **one** current Ubuntu release (`swift:6.4-resolute`, or `swift:6.4-noble` when a tool requires libraries dropped in newer releases). Do not run a matrix across two Ubuntu LTS releases (such as `noble` and `jammy`).

**Why:** Running two Ubuntu distributions doubles hosted Linux minutes on every `main`-bound PR for minimal extra signal on the same Swift toolchain.

**Exceptions:**
- Keep `swift:6.4-noble` for Linux SwiftLint jobs while the SwiftLint Linux binary still links `libxml2.so.2`.
- Keep a pinned Ubuntu/toolchain digest when working around an upstream Swift or SwiftPM regression, and document the upstream issue in a comment.

## Matrix scope, draft PRs, and `ready_for_review`

- Run the **full matrix** and hosted cross-platform jobs (Linux, Windows, Android, Wasm) only for PRs targeting `main` (plus pushes or manual dispatches on `main`). Do not trigger them on PRs targeting `v*` integration branches or stacked feature branches.
- Keep long-lived release integration PRs (`v* → main`) in **Draft** until ready to merge, and skip hosted Linux, Windows, Android, and Wasm jobs on draft PRs (`github.event.pull_request.draft == false`).
- Always declare `ready_for_review` in `on.pull_request.types`:

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
```

**Why:** GitHub's default `pull_request` trigger only listens to `[opened, synchronize, reopened]` — it omits `ready_for_review`. Without listing `ready_for_review` explicitly, clicking **Ready for review** on a draft PR will not run the skipped jobs until another commit is pushed.

- Avoid duplicating `pull_request` and `push: branches: [main]` in pure CI workflows; a PR already validates the commit before merge. Keep `push: branches: [main]` for deployment workflows (such as TestFlight uploads or release publishing).

## Top-of-stack gating

For repositories that use [PR stacks](../workflow/pull-requests.md), only run build, test, and archive jobs on the **top PR** of the stack. Check for open non-draft child PRs inside a lightweight `configure` job on `ubuntu-slim`:

```yaml
jobs:
  configure:
    runs-on: ubuntu-slim
    permissions:
      contents: read
      pull-requests: read
    outputs:
      is-top: ${{ steps.stack.outputs.is-top }}
    steps:
      - id: stack
        env:
          GH_TOKEN: ${{ github.token }}
          EVENT: ${{ github.event_name }}
          REPO: ${{ github.repository }}
          HEAD_REF: ${{ github.head_ref }}
          LABELS: ${{ join(github.event.pull_request.labels.*.name, ',') }}
        run: |
          if [[ "$EVENT" != "pull_request" || "$LABELS" == *"run-ci"* ]]; then
            echo "is-top=true" >> "$GITHUB_OUTPUT"
            exit 0
          fi
          CHILDREN=$(gh api "repos/$REPO/pulls?state=open&base=$HEAD_REF"             --jq '[.[] | select(.draft == false)] | length')
          if [[ "$CHILDREN" -gt 0 ]]; then
            echo "is-top=false" >> "$GITHUB_OUTPUT"
            echo "Skipping CI: $CHILDREN open non-draft PR(s) stacked on $HEAD_REF"
          else
            echo "is-top=true" >> "$GITHUB_OUTPUT"
          fi
```

Gate downstream jobs on `needs.configure.outputs.is-top == 'true'`.

**Why:** Rebasing a 5-PR stack triggers CI five times even though the top PR already builds and tests every lower commit. Filtering out draft children prevents a WIP draft stacked on top from suppressing CI below it, and GitHub treats skipped jobs as passed so lower PRs remain mergeable bottom-up.

**Escape hatch:** Add the `run-ci` label to a middle PR (or trigger `workflow_dispatch`) whenever you need CI to run on that PR directly.

## Automated code review (`claude-code-review.yml`)

- Run on `runs-on: ubuntu-slim`.
- Trigger on `types: [opened, ready_for_review]` — drop `synchronize` so fixup pushes and stack rebases do not burn a full billed minute on every commit. Use `@claude` comments for on-demand re-reviews.
- Skip draft PRs (`if: github.event.pull_request.draft == false`) and add `paths-ignore` for non-code files (`**.md`, `.claude/**`, `.agents/**`, `docs/**`, `LICENSE`).
- Keep interactive `claude.yml` (`@claude` mentions) on a standard Linux runner so long sessions do not hit `ubuntu-slim`'s 15-minute cap.

**Default-branch requirement:** `anthropics/claude-code-action` verifies that `claude-code-review.yml` on a PR matches the repository's default branch (`main`). Land changes to `claude-code-review.yml` directly on `main`, and verify that private repositories on GitHub Free have `CLAUDE_CODE_OAUTH_TOKEN` configured as a repository secret (private repos on Free do not inherit organization secrets). Otherwise every PR silently skips validation while still billing one minute per run.

## Do not run cache-cleanup workflows on hosted runners

Do not add `cleanup-caches.yml` or `cleanup-pr-caches.yml` workflows on GitHub-hosted Linux runners in private repositories.

**Why:** GitHub Actions caches are LRU-evicted automatically at the 10 GB per-repository cap and are not billed under `Actions storage`. Running a cleanup workflow on every closed PR and deleted branch spends paid Linux minutes to delete free storage.
