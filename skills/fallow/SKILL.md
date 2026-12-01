---
name: fallow
category: code-quality
description: Analyse a TypeScript/JavaScript codebase with the fallow command (unused files, exports and dependencies, circular dependencies, duplication, complexity hotspots, review of changed files). Use only in TS/JS projects, before a cleanup, a refactor or a commit review. Replaces the fallow MCP server.
agents: [claude, codex, opencode, gemini]
---

# fallow (command line, no MCP server)

Run it from the project root. If `fallow` is not on the PATH, use `npx fallow`. Prefer `--format compact` (one finding per line) to keep the output small; `--format json` only when you need to process the result.

| Need | Command |
|---|---|
| Review what changed before a commit | `fallow audit --format compact` (add `--changed-since main` to compare with a branch) |
| Unused files, exports, dependencies, cycles | `fallow dead-code --format compact` |
| Copy-paste duplication | `fallow dupes --format compact` |
| Complexity and hotspots | `fallow health --format compact` |
| Why an export is used or unused | `fallow dead-code --trace FILE:EXPORT_NAME` |
| Everything about one file or symbol | `fallow inspect <file or file:symbol>` |
| What an issue type means | `fallow explain <issue type>` |
| Safe automatic removal of unused code | `fallow fix` |

## Rules

- `fallow fix` deletes code: show the user what it would remove and get their agreement first.
- Narrow the scope on large repositories (`--changed-since`, a sub-folder as `--root`) instead of reading a full report.
- `fallow <command> --help` lists the other options.
