---
name: workstream-tools
category: workflow
description: Analyse Workstream data (agent sessions, context savings, projects, logs) with `workstream query`, and edit an image with `workstream image`; built-in tools, to use instead of a throwaway script. Use for a question about sessions or savings, an analysis of Workstream data, or an image edit (crop, resize, convert, assemble).
agents: [claude, codex, opencode, gemini]
---

# Workstream built-in tools

For Workstream data and for image edits, use these tools. Never a throwaway script (Python, `sqlite3`, `jq`, Pillow, ImageMagick): Workstream records such scripts as tools that were bypassed.

## `workstream query`: read-only SQL

Databases attached by default under their name: `savings`, `registry`, `places`, `logs` (for example `savings.runs`, `registry.projects`).

Tables `claude` and `codex`: one row per transcript event, with the columns `file`, `project`, `session`, `line`, `at`, `type`, `model`, `input_tokens`, `output_tokens`, `cache_read_tokens`, `cache_creation_tokens`, `tool`, `json`, `cwd`. `json` is shortened; the full line is in the original file.

```
workstream query --days 30 "SELECT date(at) AS day, SUM(output_tokens) AS output FROM claude WHERE at >= datetime('now', '-' || :days || ' days') GROUP BY day ORDER BY day"
```

Saved queries:

```
workstream query --list
workstream query usage --days 7
```

To keep an analysis that comes back, write `.workstream/queries/<name>.sql` in the project. Its header comment (`--` lines) gives the description on the first line, then the parameters as `-- :name = default : explanation`. A project query replaces the built-in query of the same name.

Details: `workstream query --help`.

## `workstream image`: image edits

Operations apply in the order given: `--crop WxH+X+Y`, `--trim`, `--resize W[xH]`, `--fit WxH`, `--fill WxH`, `--rotate 90|180|270`, `--flip h|v`, `--pad N|WxH[:colour]`, `--upscale 2|4` (model to install from the Workstream app, Settings › Images). The output goes to `-o` (a file, a folder, or a pattern with `{name}` and `{ext}`); the format follows the extension.

```
workstream image capture.png -o thumbnail.webp --resize 400 --trim --pad 16:#ffffff
workstream image a.png b.png --grid 2 -o sheet.png
workstream image info photo.jpg --json
```

Details: `workstream image --help`.

## `workstream savings`: context savings

Savings of the commands filtered by `workstream run`, by month, family, agent, origin or project.

```
workstream savings --by family --days 30
```

Details: `workstream savings --help`.
