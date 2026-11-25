# taylr Candidates

Standards that [taylr](https://github.com/brightdigit/taylr) could scaffold automatically in the future. Nothing here is wired up yet; this is an index of what could be.

| Standard | Possible taylr output |
| --- | --- |
| Lint and format rules ([style](style/README.md)) | `.swiftlint.yml`, format configuration |
| Package layout ([architecture](architecture/README.md)) | `Package.swift` skeleton, target directories |
| CI conventions ([ci-release](ci-release/README.md)) | GitHub Actions workflows |
| swift-build workflow ([ci-release/swift-build.md](ci-release/swift-build.md)) | Workflow using `brightdigit/swift-build@v1` with pinned runners and `mise` setup |
| Package checklist ([packages](packages/checklist.md)) | `README.md`, `LICENSE`, `CONTRIBUTING.md`, issue templates |
| Signing setup ([ci-release](ci-release/README.md)) | Match configuration and lane skeletons |

When a standard becomes a template, link to it from here and keep the written standard as the source of truth.
