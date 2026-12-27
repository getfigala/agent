---
name: figala
description: Deploy and run apps on Figala, the European app platform (servers in the EU, in Nuremberg). Explains how to connect (the Figala MCP server or the figala CLI), how sign-in works for an agent, which steps need the user (always a link), and which Figala skill to use next. Use when the user mentions Figala, wants to deploy or host an app in the EU, or the project has a figala.toml or a .figala folder.
license: MIT
---

# Figala

Figala runs web apps, background workers and cron jobs from a folder, a GitHub repository or a template, with Postgres
(also MariaDB and Valkey), custom domains, transactional email, file storage, logs and rollback. Every app gets
`https://<project>.figala.app`.

## 1. Pick the way in

1. **Figala MCP tools are available** (a server named `figala`): use them.
   - The hosted server (`https://mcp.figala.dev/mcp`, this plugin, claude.ai) deploys repositories and templates.
     It cannot see local files.
   - The local server (`figala mcp`) also deploys the current folder.
2. **No Figala tools:** use the CLI with JSON output: `npx -y figala@0.4.0 <command> --json` (Node 22+), or `figala` if it is
   installed. Exit codes: `0` ok, `1` error, `2` usage or confirmation needed, `3` sign-in needed.

Do not install anything on the user's machine without asking.

## 2. Signing in

- Start with `whoami` (tool) or `figala whoami --json`.
- **Not signed in and the code is in a local folder:** deploy it anyway. It works before sign-in, and the user claims it
  later with a link (skill `figala-claim`).
- **Sign-in needed:** `figala login --json` prints a link and a code and exits with 3. Give the link to the user. When they
  approve, run `figala login --continue`. On the local MCP server, the `login` tool does the same. The hosted MCP server
  signs in by itself (OAuth in the browser).
- **CI and scripts:** `https://figala.dev/auth.md` describes the setup; the user does it, not you.
- Never ask for a password, token or key in the chat, and never print one.

## 3. Steps that need the user

Each of these is a link in the result. Give it to the user unchanged, and do not open it yourself.

- `checkout_url`: a paid plan for one project (own domain, always awake, more than the free limits); free projects
  need no card.
- `github_connect_url`: install the Figala Deploy GitHub App on a repository.
- `claim_url`: keep an app deployed before sign-in.
- DNS records for a custom domain: the user sets them, you check with `domain_status`.

## 4. Rules

- Errors carry `next_step`: follow it before asking the user.
- Deployments are asynchronous: after `deploy`, call `deployment_status` with `wait_seconds: 50` until the status is
  `live` or `failed`. With the CLI, `figala deploy` waits by default.
- Ask the user before anything destructive: `rollback`, scaling to 0, sleeping an environment. The CLI needs `--yes`
  for these, and an agent gets exit code 2 without it.
- Variables are secret by default: their values never come back. Pass `plain: true` (CLI: `--plain`) only for
  non-secret values.
- Paying, changing the plan and deleting are not tools. The result gives the user a dashboard link.

## 5. Next skill

| The user wants to | Skill |
|---|---|
| deploy a folder, a repository or a template; variables, domains, email | `figala-deploy` |
| deploy without an account, or keep an app deployed before sign-in | `figala-claim` |
| understand a failed deployment, read logs, roll back | `figala-debug` |
| add or query a database, migrations, backups | `figala-postgres` |
| build or look after a WordPress site (Figala Sites) | `figala-wordpress` |
| work for clients as an agency: client room, proposals, contracts, launch, reports | `figala-agency` |

## Reference

- `https://figala.dev/agents.md`: the full guide for agents.
- `https://figala.dev/auth.md`: sign-in and claiming.
- `https://figala.dev/pricing.md`: plans and limits.
- `https://figala.dev/schema/figala.json`: the `figala.toml` schema.
