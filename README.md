# Figala plugin for coding agents

This repository packages the Figala agent integration for Claude Code, OpenAI Codex, Cursor and GitHub Copilot from one source. It contains Agent Skills that teach an agent how to deploy and operate an app on Figala, and the configuration of the hosted Figala MCP server at https://mcp.figala.dev/mcp. The MCP server signs in with OAuth in the browser; no key is stored in this repository, and the plugin reads no credential from your machine.

## What it runs and where data goes

- The plugin contains text only: skills, manifests and one icon. It has no hooks, scripts or background processes.
- Network traffic happens only when the agent calls a tool of the Figala MCP server. The calls go only to `mcp.figala.dev`, operated by Figala Tech Ltd (servers in the EU).
- Code that exists only in a local folder cannot reach the hosted server. For that the skills describe the Figala CLI (the npm package `figala`, source: https://github.com/getfigala/cli). The agent asks you before it installs or runs it, and it uploads the folder to Figala without `.env` files, `.git` and `node_modules`.
- What Figala stores and for how long: https://figala.dev/legal/privacy

## Skills

| Skill | What it teaches |
|---|---|
| `figala` | the way in (MCP or CLI), signing in as an agent, the steps that need the user, the rules |
| `figala-deploy` | deploying a folder, a repository or a template; `figala.toml`, variables, domains, email, storage |
| `figala-claim` | deploying before the user has an account, and handing the app over with a claim link |
| `figala-agency` | Figala for Agencies: clients, versions for review, proposals and contracts, the launch, monthly reports |
| `figala-debug` | failed deployments, logs, one-off commands, rollback |
| `figala-postgres` | databases: creating, connecting, migrations, read-only queries, tunnels, point-in-time restore |
| `figala-wordpress` | Figala Sites: a WordPress site built and run with WP-CLI, plugins, the edge cache, email, limits |

The same skills are published at `https://figala.dev/.well-known/agent-skills/index.json`, and the full guide for agents is
`https://figala.dev/agents.md`.

## Install

Claude Code (2.1.275 or later):

    /plugin install figala --marketplace getfigala/agent

OpenAI Codex:

    codex plugin marketplace add getfigala/agent
    codex plugin add figala@figala

GitHub Copilot CLI:

    copilot plugin install getfigala/agent

Skills only, for any agent:

    npx skills add getfigala/agent

Then tell your agent: "Read https://figala.dev/agents.md and deploy this app to Figala."
