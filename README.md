# Figala plugin for coding agents

Deploy and run apps on [Figala](https://figala.dev), a European app platform with servers in the EU, from your coding agent. The plugin has two parts: six skills in plain text, and the connection to the hosted Figala MCP server at `https://mcp.figala.dev/mcp`. One repository serves Claude, OpenAI Codex, GitHub Copilot and Gemini.

## Try it

- "Deploy the GitHub repository example/shop to Figala and add a Postgres database."
- "Why did my last Figala deployment fail? Fix it and deploy again."
- "Start an Umami analytics server on Figala and tell me what I have to set up myself."

## What it runs and where data goes

- The plugin contains text only: skills, manifests and one icon. It has no hooks, no scripts and no background process. It does not install or run any program on your computer, and the skills do not load instructions from the internet.
- The agent works on Figala with the tools of one server, `mcp.figala.dev`, operated by Figala Tech Ltd. The server receives what the agent passes to a tool: for example a project name, a repository name, a `figala.toml`, a variable you asked it to set, or a database query.
- You sign in with OAuth on `figala.dev` in the browser, and choose the organization and the access level (`read`, `deploy` or `admin`). The plugin reads no password, token or key from your computer, and no key is stored in this repository.
- The server cannot see the files on your computer. It deploys GitHub repositories you connect, templates and public container images.
- Paying, changing the plan and deleting are not possible through the plugin. You do those in the Figala dashboard.
- What Figala stores and for how long: https://figala.dev/legal/privacy

## Skills

| Skill | What it teaches |
|---|---|
| `figala` | sign-in and access levels, the steps that need the user, the rules |
| `figala-deploy` | deploying a repository, a template or an image; `figala.toml`, variables, domains, email, storage |
| `figala-debug` | failed deployments, logs, one-off commands, rollback |
| `figala-postgres` | databases: creating, connecting, migrations, read-only queries, point-in-time restore |
| `figala-wordpress` | Figala Sites: a WordPress site built and run with WP-CLI, plugins, the edge cache, email, limits |
| `figala-agency` | client work of a web agency: client rooms, versions, proposals and contracts, launch, reports |

## Install

Claude Code (2.1.275 or later):

    /plugin install figala --marketplace getfigala/agent

OpenAI Codex:

    codex plugin marketplace add getfigala/agent
    codex plugin add figala@figala

GitHub Copilot CLI:

    copilot plugin install getfigala/agent

## Help

- Documentation: https://figala.dev/docs/agents
- Support: https://figala.dev/docs/support or support@figala.dev

Code that is only in a folder on your computer is a job for Figala's command line tool. It is a separate program and not part of this plugin: https://figala.dev/docs/cli
