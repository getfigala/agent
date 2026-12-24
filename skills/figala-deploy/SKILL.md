---
name: figala-deploy
description: Deploy an app to Figala from a local folder, a GitHub repository or a template, then set variables, custom domains, email and file storage, and check that it is live. Covers figala.toml, the MCP tools deploy, connect_git, set_env, add_domain, mail_setup, add_bucket, and the matching figala CLI commands. Use when the user asks to deploy, publish, host or ship an app on Figala, or to change its configuration.
license: MIT
---

# Deploy to Figala

First read the `figala` skill (the way in and sign-in). Tool names below are MCP tools; the CLI command is in brackets.

## 1. Choose the source

| The code is | Do |
|---|---|
| in the current folder | local MCP `deploy` without `repo` (`figala deploy --json`); the project is created from the folder name or `figala.toml` |
| in a GitHub repository | `connect_git` with `repo: "owner/name"` and `branch` (`figala git connect owner/name`), then `deploy` with `repo: true` |
| not written yet, or a ready app (Umami, n8n, Ghost and others) | `list_templates`; a `direct` template: `deploy` with `template` (`figala templates deploy <id>`), it deploys into the project at once; a `repository` template: also `repo_name` (`figala templates deploy <id> --repo <name>`). Tell the user the template's `notes` (first sign-in, licence limits). A `starts_private` template (its first visitor becomes the admin) is private to the organization until setup: when it is live, the user opens the address, signs in with Figala and finishes the setup; only then `set_protection` with `none` (`figala protection off`) |

- The hosted MCP server cannot see local files. For a folder, use the CLI: `npx -y figala@0.3.0 deploy --json`.
- If Figala Deploy cannot see the repository, the result has `github_connect_url`: give it to the user, then call
  `connect_git` again.
- A push to the connected branch deploys by itself. A pull request gets a preview at its own address.

## 2. Wait until it is live

`deploy` returns `deployment_id` at once. Call `deployment_status` with `deployment_id` and `wait_seconds: 50` until the
status is `live` (or `failed`, then use the `figala-debug` skill). The app is at `https://<project>.figala.app`;
`project_status` shows every address.

The app must listen on the `PORT` environment variable, on `0.0.0.0` (not `localhost`).

## 3. figala.toml (optional)

Put it in the repository root. Without it, Figala uses the `Dockerfile` in the root, or detects the build (Railpack). Check it with
`validate_config` before deploying.

```toml
project = "shop"

[services.web]
type = "web"                 # web | worker | cron | static | image
start = "node server.js"     # optional
health = "/healthz"          # optional; without it a TCP check on the port
predeploy = "npm run migrate"   # runs once before the switch; on failure the old version stays

[services.web.env]
NODE_ENV = "production"
DATABASE_URL = "${{db.DATABASE_URL}}"   # a reference, resolved at deploy time

[databases.db]
engine = "postgres"          # postgres | mariadb | valkey

[mail]
smtp = true                  # services get SMTP_URL
```

Never put secrets in `figala.toml`: set them with `set_env` (secret by default).

The project has a `docker-compose.yml`: do not translate it by hand. `validate_config` with `compose` (the file's text)
returns the matching `figala.toml`, `notes` to tell the user, and `set_after`: the variables to set after the first deploy.

## 4. Variables

- `set_env` with `variables: { KEY: "value" }`; secret by default. `plain: true` for non-secret values, `build: true` for
  values needed at build time. The result says `requires: "redeploy"` or `"rebuild"`: deploy again so the app gets them.
- `get_env` lists keys; secret values come back as `null`.
- CLI: `figala env set KEY=value` (secret values from stdin: `figala env set KEY --stdin`).

## 5. Custom domain

1. `add_domain` with `hostname`. The result has `records`: give them to the user for their DNS provider.
2. After the user sets them, call `domain_status` with `check: true` until `status` is `active` (the certificate follows).
3. An apex domain (`example.com`) needs `apex_mode`: `cloudflare`, `redirect` or `serve` (the result explains them).

## 6. Email, storage

- `mail_setup` with `enabled: true`: services get `SMTP_URL`. To send from the user's domain, pass `domain`: the result
  has three CNAME records for the user. `mail_dns_status` shows progress. Transactional email only, no mailboxes.
- `add_bucket` with `name`: the services get the `S3_*` variables of an S3-compatible store in the EU (`get_env` lists
  their names). Redeploy after.

## 7. Report to the user

The address, what was created (project, services, database), what still needs them (links, DNS records), and how to
deploy again (`git push`, or `figala deploy`).
