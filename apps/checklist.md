# App Checklist

**Draft.** Adjust to match how BrightDigit actually starts and ships apps.

## Starting an app

- [ ] Repository created, with a clear `README.md`
- [ ] Project structure (Xcode project or Tuist) follows the architecture standards
- [ ] Lint and format configuration in place
- [ ] CI workflow for build and test
- [ ] Code signing set up with Match (see [`ci-release/`](../ci-release/README.md))
- [ ] Privacy manifest and required usage descriptions reviewed

## Before a release

- [ ] Tests pass on target devices and OS versions
- [ ] Accessibility checked (Dynamic Type, VoiceOver)
- [ ] App Store metadata, screenshots, and privacy answers current
- [ ] Marketing site pre-release checklist complete, including privacy-vs-binary audit (see [`websites/`](../websites/README.md) and [launch checklist](../websites/launch-checklist.md))
- [ ] Build uploaded to TestFlight and verified
- [ ] Release notes written
