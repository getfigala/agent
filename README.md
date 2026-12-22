# Figala plugin for coding agents

This repository packages the Figala agent integration for Claude Code, OpenAI Codex, Cursor and GitHub Copilot from one source. It contains Agent Skills that teach an agent how to deploy and operate an app on Figala, and the configuration of the hosted Figala MCP server at https://mcp.figala.dev/mcp. The MCP server signs in with OAuth in the browser; no key is stored in this repository. The plugin sends nothing anywhere by itself: network traffic happens only when the agent calls a Figala MCP tool. Code that exists only in a local folder is deployed with the Figala CLI (`npx figala deploy`), which the skills explain.

## Skills

| Skill | What it teaches |
|---|---|
| `figala` | the way in (MCP or CLI), signing in as an agent, the steps that need the user, the rules |
| `figala-deploy` | deploying a folder, a repository or a template; `figala.toml`, variables, domains, email, storage |
| `figala-claim` | deploying before the user has an account, and handing the app over with a claim link |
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
