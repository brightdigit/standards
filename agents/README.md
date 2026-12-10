# Working with coding agents

How BrightDigit repositories are set up for coding agents such as Claude Code.

## Keep project memory in the repository

**Rule:** An agent's memory of a project lives in the repository, committed to git, in two files:

| File | Holds | Format |
| --- | --- | --- |
| `.claude/agent-notes.md` | Corrections and always/never instructions from the people working with the agent | One line per instruction, newest at the bottom |
| `.claude/memory/MEMORY.md` | An index of project facts: decisions, constraints, gotchas, and context that the code and git history don't show | One line per fact, linking to its own file in `.claude/memory/` |

The agent instruction file (`CLAUDE.md`, `AGENTS.md`, `.cursorrules` or the equivalent) has a `## Memory & Corrections Convention` section that tells the agent to:

1. Read both files before doing any work.
2. Add a line to `agent-notes.md` whenever someone corrects it or gives an always/never instruction, without being asked.
3. Add a memory file and an index line when it learns a project fact worth keeping.
4. Update or remove a line or file that a newer instruction or fact replaces, rather than keeping both.
5. Never save project memory in its built-in or global memory. The built-in memory holds only one pointer to these files.

**Why:** Memory kept in the repository is versioned, reviewed in pull requests, and shared with every person and agent that works there. Built-in agent memory is private to one user and one tool. See [decision 0003](../decisions/0003-in-repo-agent-memory.md).

**Example:** The `agent-memory` skill in [brightdigit/skills](https://github.com/brightdigit/skills) sets a repository up this way.

**Exceptions:** Personal preferences that aren't about the project, such as how someone likes answers formatted, stay in the agent's own memory.

Keep these files free of secrets, credentials, private repository links, and client details. In a public repository they are public.
