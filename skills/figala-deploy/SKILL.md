---
name: figala-deploy
description: Deploy an app to Figala from a GitHub repository, a template or a container image, then set variables, a custom domain, email and file storage, and check that it is live. Covers figala.toml and the tools create_project, add_service, connect_git, deploy, set_env, add_domain, mail_setup and add_bucket. Use when the user asks to deploy, publish, host or ship an app on Figala, or to change its configuration.
license: MIT
---

# Deploy to Figala

First read the `figala` skill (sign-in, the steps that need the user, the rules). The names below are tools of the Figala
MCP server.

## 1. Choose the source

`create_project` with a `name` gives a free project (no card) at `<name>.figala.app`. Then:

| The code is | Do |
|---|---|
| in a GitHub repository | `add_service` with `name: "web"`, `connect_git` with `repo: "owner/name"` and `branch`, then `deploy` with `repo: true` |
| a ready app (Umami, n8n, Ghost and others) | `list_templates`, then `deploy` with `template`. A `direct` template goes into the project at once; a `repository` template also needs `repo_name` and creates that repository on GitHub |
| a public container image | `add_service` with `type: "image"`, `image` and `port`; it deploys at once |
| only in a local folder | the server cannot read it: tell the user that it has to be in a GitHub repository first |

- If Figala cannot see the repository, `connect_git` returns `github_connect_url`: give it to the user, then call
  `connect_git` again.
- A push to the connected branch deploys by itself. A pull request gets a preview at its own address.
- Tell the user a template's `notes` (first sign-in, licence limits). A template marked `starts_private` is open only to the
  organization until its setup is done, because its first visitor becomes the admin. When it is live, the user opens the
  address, signs in with Figala and finishes the setup. Then ask the user, and call `set_protection` with `none`.

## 2. Wait until it is live

`deploy` returns `deployment_id` at once. Call `deployment_status` with `deployment_id` and `wait_seconds: 50` until the
status is `live`, or `failed` (then use the `figala-debug` skill). `project_status` shows every address.

The app must listen on the `PORT` environment variable, on all network interfaces (`0.0.0.0`).

## 3. figala.toml (optional)

Put it in the repository root. Without it, Figala uses the `Dockerfile` in the root, or detects the build. Check it with
`validate_config` before deploying; it reports every error with its line.

```toml
project = "shop"

[services.web]
type = "web"

[databases.db]
engine = "postgres"

[mail]
smtp = true
```

| Key | Meaning |
|---|---|
| `type` | `web`, `worker`, `cron`, `static` or `image` |
| `start` | the start command, when the detected one is not right |
| `health` | the path of a health check; without it Figala checks that the port answers |
| `predeploy` | a command that runs once before the switch, for example the migration; if it fails, the old version stays |
| `engine` | `postgres`, `mariadb` or `valkey` |
| `smtp` | the services get `SMTP_URL` |

The app gets `DATABASE_URL` for the database by itself. Values that are not secret can go into the `env` table of the service.

Never put secrets in `figala.toml`: set them with `set_env`.

If the project has a Compose file, do not translate it by hand. `validate_config` with `compose` (the file's text)
returns the matching `figala.toml`, `notes` to tell the user, and `set_after`: the variables to set after the first deploy.

## 4. Variables

- `set_env` with `variables: { KEY: "value" }`; secret by default. `plain: true` for values that are not secret,
  `build: true` for values needed at build time. The result says `requires: "redeploy"` or `"rebuild"`: deploy again so the
  app gets them (`deploy` with `redeploy: true`, or with `repo: true` for a rebuild).
- `get_env` lists the names; secret values come back as `null`.

## 5. Custom domain

1. `add_domain` with `hostname`. The result has `records`: give them to the user for their DNS provider.
2. After the user has set them, call `domain_status` with `check: true` until `status` is `active` (the certificate follows).
3. An apex domain (`example.com`) needs `apex_mode`: `cloudflare`, `redirect` or `serve` (the result explains them).

## 6. Email and storage

- `mail_setup` with `enabled: true`: the services get `SMTP_URL`. To send from the user's domain, pass `domain`: the result
  has three CNAME records for the user, and `mail_dns_status` shows the progress. App email only, no mailboxes.
- `add_bucket` with `name`: the services get the `S3_*` variables of an S3-compatible store in the EU (`get_env` lists
  their names). Redeploy after it.

## 7. Report to the user

The address, what was created (project, services, database), what still needs them (links, DNS records), and that a push to
the connected branch deploys again.
