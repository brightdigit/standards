# 0003. Keep coding agents' project memory in the repository

- **Status:** accepted
- **Date:** 2026-12-10

## Context

Coding agents such as Claude Code and Cursor keep their own memory of a project: corrections, standing instructions, and facts they learned along the way. That memory lives outside the repository, in a per-user folder or a vendor's service. So it isn't versioned, nobody reviews it, a teammate or a different agent working in the same repository never sees it, and it is lost when the machine or the tool changes.

## Decision

A BrightDigit repository that agents work in keeps their project memory in the repository, committed to git, as described in [agents/README.md](../agents/README.md):

- `.claude/agent-notes.md` logs corrections and always/never instructions.
- `.claude/memory/` holds project facts, one file per fact, indexed in `.claude/memory/MEMORY.md`.
- The agent instruction file (`CLAUDE.md`, `AGENTS.md` or the equivalent) names both as the source of truth.

An agent's built-in memory holds a single pointer to these files and nothing project-specific.

## Consequences

- Memory is reviewed in pull requests like any other change, and a wrong memory is fixed with a commit.
- Every person and every agent working in the repository reads the same notes.
- Memory files are public in public repositories, so they must stay free of secrets, private repository links, and client details, like everything else here.
- Agents have to be told to use these files. Setting a repository up is a one-time step, done with the `agent-memory` skill in [brightdigit/skills](https://github.com/brightdigit/skills).
