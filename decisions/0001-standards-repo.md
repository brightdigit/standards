# 0001. Keep standards in their own repository

- **Status:** accepted
- **Date:** 2026-11-25

## Context

BrightDigit has a `skills` repository of Claude-facing instructions and a `taylr` CLI that scaffolds Swift projects. Both need to reflect the same conventions, but neither is a good home for the reasoning behind them: skills are shaped by how Claude loads them, and taylr is shaped by what it can generate.

## Decision

Standards and their rationale live in this repository, written for people first. `skills` and `taylr` reference it. A skill does not state a rule that is not first written here.

## Consequences

- A rule has one source of truth, so skills and templates cannot drift apart.
- Changing a rule is a deliberate edit here, with reasoning recorded in `decisions/`.
- The repository is public, so it must stay free of secrets, private repository links, and client details.
