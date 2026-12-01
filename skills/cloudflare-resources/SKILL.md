---
name: cloudflare-resources
category: cloud
description: Inspect and change Cloudflare resources of a project (D1 databases, KV namespaces, R2 buckets, Worker secrets, deployments, versions, live logs) with the wrangler command. Use in projects that deploy to Cloudflare (wrangler.toml, wrangler.json or wrangler.jsonc present). Replaces the Cloudflare MCP server.
agents: [claude, codex, opencode, gemini]
---

# Cloudflare resources with wrangler (no MCP server)

Run wrangler through the project (`npx wrangler`, `pnpm wrangler`, or the package script) so that the project's own version is used. Run it from the folder that holds the wrangler configuration.

## Account

- wrangler uses the `account_id` of the project's configuration, or the `CLOUDFLARE_ACCOUNT_ID` variable when set.
- When several accounts are available and the project names none, run `wrangler whoami`, then ask the user which account to use. Never guess.
- Not logged in: ask the user to run `wrangler login` themselves.

## Commands

| Need | Command |
|---|---|
| List D1 databases | `wrangler d1 list --json` |
| Query D1 | `wrangler d1 execute <database> --remote --command "SELECT …" --json` (`--local` for the dev database) |
| Run a SQL file on D1 | `wrangler d1 execute <database> --remote --file <file.sql>` |
| D1 migrations | `wrangler d1 migrations list <database> --remote`, then `apply` |
| KV keys | `wrangler kv key list --binding <BINDING> --remote`, `wrangler kv key get <key> --binding <BINDING> --remote` |
| R2 object | `wrangler r2 object get <bucket>/<key> --remote --file <dest>` |
| Worker secrets | `wrangler secret list` |
| Deployments and versions | `wrangler deployments list`, `wrangler versions list` |
| Live logs | `wrangler tail --format json` (stop it once you have what you need) |

Always pass `--remote` or `--local` explicitly for D1, KV and R2: the default target differs between commands.

## Rules

- Read before you write. Anything that changes remote data or production asks for the user's agreement first, naming the account, the resource and the exact command: `d1 execute` with a write statement or a file, `migrations apply`, `kv key put/delete`, `r2 object put/delete`, `secret put/delete`, `deploy`, `versions deploy`, `delete`.
- Prefer `SELECT` with a `LIMIT` and `--json` for queries, so the output stays small.
- Never print secret values; `secret list` shows names only.
- `wrangler <command> --help` gives the options of the installed version; check it rather than relying on memory.
