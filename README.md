# BrightDigit Standards

How BrightDigit builds Swift software: the conventions we follow, and why.

This repository is the written source of truth for our Swift work across apps, packages, and server-side projects. Each standard states the rule and the reason behind it, so you can adopt it, adapt it, or argue with it.

> **Status:** early draft. Sections marked **Draft** are proposals and have not been confirmed as final BrightDigit practice yet.

## Contents

| Area | What it covers |
| --- | --- |
| [`style/`](style/README.md) | Code style, naming, formatting, linting |
| [`architecture/`](architecture/README.md) | Package structure, concurrency, dependencies |
| [`workflow/`](workflow/README.md) | Repository layout with git trees, branches, commits, pull requests and stacks |
| [`testing/`](testing/README.md) | Test frameworks, coverage, what to test |
| [`ci-release/`](ci-release/README.md) | CI conventions, code signing with Match, versioning, releases |
| [`packages/`](packages/checklist.md) | Checklist for starting and shipping an open-source package |
| [`apps/`](apps/checklist.md) | Checklist for starting and shipping an app |
| [`websites/`](websites/README.md) | App marketing websites: Astro stack, CSP, privacy audit, SEO/GEO, CI, and launch milestones |
| [`agents/`](agents/README.md) | How repositories are set up for coding agents |
| [`decisions/`](decisions/) | Short decision records explaining why a standard exists |

## How this fits with other BrightDigit repositories

- **standards** (this repo) holds the rules and the reasoning. It is written for people first.
- [**skills**](https://github.com/brightdigit/skills) holds instructions that help Claude apply these rules while working. A skill links to the standard it enforces and does not restate it.
- [**taylr**](https://github.com/brightdigit/taylr) scaffolds new Swift apps and packages. Some standards here can become templates it generates; the list of candidates lives in the [taylr repository](https://github.com/brightdigit/taylr/blob/main/docs/standards-candidates.md).

The dependency runs one way: `skills` and `taylr` point at `standards`, not the reverse. If a rule appears in a skill, it should first exist here.

## Writing a standard

Each standard should give:

1. **The rule**, stated plainly.
2. **Why**, in a sentence or two.
3. **An example**, preferably from a public BrightDigit package such as [MistKit](https://github.com/brightdigit/MistKit).
4. **Exceptions**, if any.

Keep examples free of secrets, private repository links, and client details.

## License

[MIT](LICENSE)
