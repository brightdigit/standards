# CI and Release

**Draft.** Fill in each rule with its reason and a public example.

## Continuous integration

- GitHub Actions is the CI system.
- Swift package builds and tests go through `brightdigit/swift-build`; runner versions are pinned; see [swift-build.md](swift-build.md).
- Conventions for workflow names, triggers, and the build/test/lint matrix.
- Which jobs run on GitHub-hosted runners and which need self-hosted macOS runners.
- Caching, and keeping CI time and cost down.

## Secrets

BrightDigit projects use secrets for signing, API access, and publishing. Secret values never live in a repository. They are stored in the CI provider's secret store and injected at run time. Document the names a workflow expects, never the values.

## Code signing with Match

We use [fastlane Match](https://docs.fastlane.tools/actions/match/) to manage certificates and provisioning profiles.

To document here:

- Why Match: one shared, reproducible signing setup instead of per-machine certificates
- Repository and storage setup, and how access is restricted
- How the encryption passphrase is stored and rotated (never in the repo)
- Lane conventions for development, ad hoc, and App Store builds
- Onboarding a new machine or CI runner

## Versioning and releases

- Semantic versioning for packages
- Tagging and release notes
- App Store and TestFlight release flow
- Changelog conventions
