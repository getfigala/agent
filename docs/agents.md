---
title: Figala for AI agents
description: How an AI coding agent sets up Figala, signs in, deploys an app with a database, and operates it.
url: https://figala.dev/agents.md
---

# Figala for AI agents

These are instructions for you, an AI coding agent. Figala is a European app platform: it runs web apps, background
workers and cron jobs, with Postgres (also MariaDB and Valkey), custom domains, transactional email, file storage, logs
and rollback. The servers are in the EU (Nuremberg). Every app gets `https://<project>.figala.app`.

You can do almost everything yourself. Four things need the user, and each one is a link you give them: a paid
plan (own domain, an app that never sleeps, more than the free limits), connecting GitHub, claiming an app deployed before sign-in, and DNS records for their own domain.

What you can tell the user, because the platform enforces it: the price is fixed, and on a paid plan reaching a limit
never takes the app offline and there is no overage fee; you cannot spend their money (payments, plan changes, add-ons
and cancelling are theirs, signed in to the dashboard); deleting asks for confirmation, and a deleted project can be
restored for 7 days.

## 1. Set yourself up (do this first)

1. **Check what you already have.** If you have tools from an MCP server named `figala`, skip to step 3.
2. **Ask the user before installing anything.** Say what you want to install and why, then use the line for your agent:

| Agent | Preferred setup | Gives you |
|---|---|---|
| Claude Code | `/plugin install figala --marketplace getfigala/agent` | skills and the hosted MCP server |
| OpenAI Codex | `codex plugin marketplace add getfigala/agent`, then `codex plugin add figala@figala` | skills and the hosted MCP server |
| GitHub Copilot CLI | `copilot plugin install getfigala/agent` | skills and the hosted MCP server |
| Cursor | MCP server `https://mcp.figala.dev/mcp` in `~/.cursor/mcp.json` with `"auth": { "CLIENT_ID": "<from the Figala docs>" }` | the hosted MCP server |
| VS Code | `.vscode/mcp.json`: `{ "servers": { "figala": { "type": "http", "url": "https://mcp.figala.dev/mcp" } } }` | the hosted MCP server |
| any other agent | `npx skills add getfigala/agent` and the CLI below | skills and the CLI |
| claude.ai | Settings → Connectors → Add custom connector, URL `https://mcp.figala.dev/mcp` | the hosted MCP server |

   - The **hosted MCP server** (`https://mcp.figala.dev/mcp`) signs in with OAuth in the browser. It deploys
     repositories and templates; it cannot see files on this machine.
   - To deploy the **current folder**, use the CLI: `npx figala@latest deploy --json` (Node 22+), or the local MCP server
     of the installed CLI: `claude mcp add --scope user figala -- figala mcp`; Codex: `codex mcp add figala -- figala mcp`.
   - Prefer one setup. Do not add the hosted and the local server under the same name.
3. **Verify:** call `whoami` (or `figala whoami --json`). A result means the setup works, even if nobody is signed in.

## 2. Sign in

Read `https://figala.dev/auth.md`. In short:

- A local folder can be deployed **before sign-in**: the app is private until the user claims it with a link
  (`claim_url`, 15 minutes), and it is deleted after an hour without a claim.
- To sign in, `figala login --json` prints a link and exits with code 3: give the link to the user, then run
  `figala login --continue`. The local MCP server has a `login` tool for the same. The hosted server signs in through
  its own OAuth flow.
- In CI: the `FIGALA_TOKEN` environment variable (an API token from the dashboard). Never ask for a token or password in
  the chat, and never print one.

## 3. Deploy an app with a database

From a folder (CLI):

```bash
npx figala@latest deploy --json        # creates the project from the folder name or figala.toml, waits until live
npx figala@latest db create --json     # Postgres; the app gets DATABASE_URL (a secret reference)
npx figala@latest redeploy --json      # so the app picks up DATABASE_URL
```

From a GitHub repository (MCP tools):

1. `create_project` with `name`: the project is free (no card, at `<name>.figala.app`); with a paid `plan` and no
   subscription it is created free, and `checkout_url` moves it to that plan.
2. `add_service` with `name: "web"`, then `connect_git` with `repo: "owner/name"`. If the result has
   `github_connect_url`, the user installs the Figala Deploy GitHub App, then call `connect_git` again.
3. `add_database`, then `database_status` with `wait_seconds: 50` until `ready`.
4. `deploy` with `repo: true`, then `deployment_status` with `wait_seconds: 50` until `live`.

The app must listen on the `PORT` environment variable on `0.0.0.0`. An optional `figala.toml` in the repository root
describes services, databases and email; its schema is `https://figala.dev/schema/figala.json`; check it with
`validate_config`.

## 4. Operate

| Intent | MCP tool | CLI |
|---|---|---|
| state of a project | `project_status`, `list_deployments` | `figala status`, `figala deployments` |
| why a deployment failed | `explain_failure` | `figala deploy --json` (in the error) |
| logs | `logs` | `figala logs --since 1h`, `figala logs --build` |
| variables | `set_env`, `get_env` | `figala env set KEY=value`, `figala env` |
| custom domain | `add_domain`, `domain_status` | `figala domains add <host>`, `figala domains status <host>` |
| email | `mail_setup`, `mail_dns_status`, `mail_log` | `figala mail enable`, `figala mail domains add <domain>` |
| one-off command | `run_job` | `figala job run -- <command>` |
| database query (read-only) | `query_database` | `figala db query` |
| file storage | `add_bucket` | `figala.toml` `[buckets.<name>]` |
| roll back | `rollback` | `figala rollback --yes` |
| export everything | `export_project` (again with `export_id` for the status) | `figala export` |

- Errors carry `next_step`. Follow it before asking the user.
- Deployments are asynchronous: poll `deployment_status` with `wait_seconds: 50`, not in a tight loop.
- Results never contain secrets: secret variable values come back as `null`.

## 5. Before destructive actions

Ask the user first, every time: `rollback`, scaling a service to 0, sleeping an environment, approving a preview from a
fork, and deleting a project, a service, a database or a file storage. The CLI refuses these without `--yes` and exits
with code 2 for an agent; pass `--yes` only after the user said yes. A deleted project can be restored for 7 days
(`figala projects restore`). Paying, changing a plan or add-ons, cancelling, and erasing a project at once are not
possible with a token or over MCP: the answer is 403 (`auth.session_required` or `auth.token_not_allowed`), and you
give the user the dashboard link.

## 6. If something fails

- `auth.required` or exit code 3: sign in (section 2).
- `auth.insufficient_scope` (403): the connection has a lower access level than the action needs; the user reconnects
  and chooses a higher level.
- `billing.payment_required` (402): the action needs a paid plan (`reason`: domain, always_awake, free_projects,
  free_limit, ...); give the user `checkout_url`, the checkout moves that project to Pro or Business.
- A failed deployment: `explain_failure`; the previous version keeps running.
- `retryable: true`: try again later.

## 7. Report to the user

What you created (project, services, database, domain), the address, what still needs them (each link), and how to
deploy again (`git push` or `figala deploy`).

## Reference

- Documentation: `https://figala.dev/docs` (every page also as Markdown with `.md`; all of it in one file:
  `https://figala.dev/llms-full.txt`); the error codes: `https://figala.dev/docs/errors.md`
- Sign-in and claiming: `https://figala.dev/auth.md`
- Plans and limits: `https://figala.dev/pricing.md` (machine-readable: `https://figala.dev/pricing.json`)
- Skills: `https://figala.dev/.well-known/agent-skills/index.json`
- Index of these documents: `https://figala.dev/llms.txt`
