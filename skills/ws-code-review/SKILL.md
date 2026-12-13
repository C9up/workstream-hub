---
name: ws-code-review
category: workflow
description: Review the code of a Workstream project for real problems: bugs, side effects, security flaws, performance and sub-optimal code, duplication, bad practices, weak architecture and drift from the project's own rules. Each finding is verified before it is reported; proven bugs are filed with report_bug, the rest is kept in the journal. Use when the user runs /ws-code-review, optionally with a target (a path, a commit or range, a story or bug), or asks for a code review or an audit of the code.
agents: [claude, codex, opencode, gemini]
---

# Review the code

The user runs this to get an honest, verified review of the code. Running it is their agreement to file as bugs the defects you prove, and only those. Use the tools of the `workstream` MCP server; if the project contains other Workstream projects, review the one the user names, otherwise the current one.

Do not fix anything during the review: the review says what is wrong and why, the fix is a separate task.

## 1. Scope

Take the target from the user's words:

- **Nothing**: the uncommitted changes plus the commits not yet pushed (`git diff HEAD`, `git log @{upstream}..`). No upstream, or nothing there: the commits of the last working day (`git log --since=...`). Still nothing: say so and stop.
- **A path** (file or folder): that code as a whole, not only its recent changes.
- **A commit or a range** (`abc123`, `HEAD~5..`, `main..feature`): those commits.
- **A story or a bug** (`story 27-06`, `bug 038`): its commits (`bug_commits` for a bug; for a story, its `commits` field or the commits that name it).
- **`all`**: the whole project, area by area, starting with the code that changed most in the last month (`git log --since=1.month --name-only`).

Review committed or staged work as it is; never edit the files of someone still working in them.

## 2. Learn the project's rules first

Drift can only be judged against what the project decided. Before reading the code:

- `context`, then the project's instructions (`AGENTS.md`, `CLAUDE.md`, contributing docs, lint and format configs).
- `search_knowledge` on the areas in scope: preferences, mistakes not to repeat, architecture decisions, processes.
- For a story or a bug: `read_doc` on it, with its acceptance criteria and its reviews.

Note the rules that apply; a finding of drift quotes the rule it breaks.

## 3. Read with each lens

Read the code in scope and the code it calls or is called by: a defect often sits at the boundary, not in the diff. Go lens by lens. If your agent can run sub-agents in parallel, give each one a lens, the scope and the project's rules, and merge their findings; do not hand them your own conclusions.

1. **Bugs**: wrong logic, off-by-one, unhandled `None`/`null`/error paths, wrong conditions, races and ordering, state not reset, resources not released, wrong units or encodings, time zones, cases the code forgets (empty, huge, concurrent, missing file, offline).
2. **Side effects**: a change that breaks a caller, an event or a hook it did not know about; shared state mutated in place; a write, a network call or a process started from code that should only read; a global listener, timer or watcher that is never removed; a rename that leaves an old name in use.
3. **Security**: injection (shell, SQL, path, HTML), paths that escape their folder, secrets in code or logs, unchecked input from files, network or other processes, permissions wider than needed, unsafe deserialization, data sent outside without the user knowing.
4. **Performance and sub-optimal code**: work repeated on every event or render (re-render storms, a reload of everything when one item changed, state replaced by an equal copy); I/O or blocking work on a UI or main thread; N+1 reads; polling where an event exists; unbounded caches, lists or logs; generated or bundled output far larger than what is used; heavy work at startup that could wait. Back a performance finding with a number when you can (count, size, time).
5. **Duplication**: the same logic written twice or more, a helper that already exists in the project and was rewritten, copy-pasted blocks that have already started to diverge.
6. **Bad practices**: swallowed errors, `unwrap`/forced casts on data that can be missing, magic values, dead code, misleading names, comments that say something the code no longer does, missing tests for a branch that matters, tests that cannot fail.
7. **Architecture**: a module that does too much, a dependency in the wrong direction, a layer that is bypassed, state kept in two places, an abstraction that fits one caller only, a boundary (UI and backend, core and app) crossed in the wrong place.
8. **Drift**: code that breaks a rule of the project (step 2), or that does something the project already does differently elsewhere; quote the rule or the place that does it right.

## 4. Verify every finding

A finding is reported only once it is backed by evidence. For each one:

- Read the surrounding code and the callers; check that the case can really happen.
- Prove it when you can: a test that fails, a command and its output, a measurement, a reproduction. Stay read-only on the user's real data, and prefer the narrowest check (one test, one file) over a full build.
- Give it a status: **proven** (evidence in hand), **likely** (the reasoning holds, but no proof could be run here), or drop it. A speculation you cannot support is not a finding.
- Write a concrete failure scenario: which input or state, which wrong result or crash, for whom.

Drop what is a matter of taste, what a linter already enforces, and features that were never asked for (those belong in a new story, not in a review).

## 5. Record

- **Proven bug** (wrong behaviour, side effect, security flaw): `report_bug`, one bug per defect, with the scenario, the evidence (command and output, or test), the file and line, and the expected behaviour. Check first with `list_work` that it is not already filed.
- **Everything else** (likely bugs, performance, duplication, bad practices, architecture, drift): one `append_journal` entry titled `Code review: <scope>`, with every finding listed so none is lost.
- For a story or a bug in review that the findings concern, add `add_review` on it (`kind: rework` if a finding blocks it, `suggestion` otherwise).

## 6. Report

Answer in the user's language. Findings ranked by severity: security and proven bugs first, then side effects, performance, architecture and drift, then duplication and bad practices. One block per finding: the lens, `file:line`, what is wrong, the failure scenario, the evidence or the status `likely`, and the fix you would suggest in one or two lines. End with the bugs filed, the journal entry written, and what could not be checked here (and how the user can check it).

## Rules

- Evidence over volume: five verified findings are worth more than thirty guesses. Say plainly when the code in scope is sound.
- Quote the code you criticise with its `file:line`; never describe code you did not read.
- Do not change the code, the states or the frontmatter by hand during the review; use `report_bug`, `append_journal` and `add_review` only.
- Something broken outside the scope is still worth a bug, filed the same way, and named as outside the scope in the report.
