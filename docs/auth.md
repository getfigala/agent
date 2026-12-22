---
title: Signing in to Figala as an agent
description: The ways an AI agent authenticates to Figala, deploying before sign-in, and handing an app over with a claim link.
url: https://figala.dev/auth.md
---

# Signing in to Figala as an agent

Pick the first one that fits:

1. `FIGALA_TOKEN` is set, or `figala whoami --json` shows a signed-in user: you are done.
2. You have the hosted MCP server (`https://mcp.figala.dev/mcp`): it signs in by itself with OAuth (section 4).
3. The user can sign in now: device code (section 2).
4. The user has no account yet, or is not at the keyboard: deploy before sign-in, then hand over a claim link
   (section 3).

Never ask for a password, token or key in the chat, never print one, and never put one in a file you commit.

## 1. API tokens (CI, scripts)

- Created by a signed-in user in the dashboard: `fgl_…`, bound to one organization, with scope `read`, `deploy` or
  `admin` (`admin` includes `deploy`, `deploy` includes `read`), and an expiry of at most one year.
- Use it as the `FIGALA_TOKEN` environment variable: the CLI and the local MCP server (`figala mcp`) read it.
- It is not valid on the hosted MCP server (a different audience).

## 2. Device code (an agent with a user present)

1. `figala login --json`: prints `verification_uri_complete` and `user_code`, and exits with code 3. It does not wait.
2. Give the link to the user. They sign in, see where the request came from (client, address, country, time), and
   approve it only if they started it.
3. `figala login --continue`: waits for the approval and stores the credentials (the system keychain, or a `0600` file
   where there is none). The local MCP server: the `login` tool, called twice.

## 3. Deploy before sign-in, then claim

For a folder, with nobody signed in. Only the person who claims the app can open it until then.

- CLI: `figala deploy --json` with nobody signed in, then `figala claim --json`. The local MCP server's `deploy` tool
  returns `claim_url` directly.
- API: `POST https://api.figala.dev/v1/sandbox/deployments` without authentication returns `id`, `url`, `expires_at`,
  `agent_token` and `granted` (deploy, variables, database, logs: yes; domain, mail, volume, public access: no). Upload
  and build with `Authorization: Bearer <agent_token>`; `POST /v1/sandbox/deployments/{id}/claim` returns `claim_url`,
  `user_code`, `expires_in` and `interval`.

Rules:

- The app lives one hour without a claim. A claim link works for 15 minutes; asking for a new one cancels the previous
  one. Create it only when the user is ready to open it.
- Give `claim_url` to the user unchanged, never open it yourself, never send it to anyone else: whoever accepts it gets
  the app.
- Poll `GET /v1/sandbox/deployments/{id}` (or `figala claim --wait`) every `interval` seconds until `status` is
  `claimed`.
- The claim gives you no access to the user's account: the sandbox token stops working, and the CLI needs
  `figala login` (section 2) to continue.
- After the claim the app belongs to the user's personal organization as a free project (no card) and goes public after
  a short content check; the user can choose its address on the claim page (the `sb-` address redirects for 30 days).
- A daily limit per network address applies, and the platform may refuse new deployments before sign-in when it is
  busy (`sandbox.daily_limit`, `sandbox.no_capacity`): then sign in.

## 4. OAuth for the hosted MCP server

For MCP clients (claude.ai, Claude Code, Codex, Cursor, VS Code). You do not implement this; your client does.

- Protected resource metadata: `https://mcp.figala.dev/.well-known/oauth-protected-resource/mcp`; authorization server
  `https://figala.dev/api/auth` (metadata at `https://figala.dev/.well-known/oauth-authorization-server/api/auth`).
- Client registration: Client ID Metadata Documents (the client's `client_id` is the URL of its metadata) with PKCE
  (S256) and no client secret. Dynamic client registration is off. Cursor uses a pre-registered client ID.
- Scopes: `read`, `deploy`, `admin`. The user chooses the organization and the level when they approve; the token works
  in that organization only. Access tokens last one hour; `offline_access` gives a refresh token.
- A tool that needs a higher level answers `403` with `WWW-Authenticate: Bearer error="insufficient_scope", scope="…"`:
  the user reconnects and chooses a higher level.
- The user's membership and role are checked on every call: removing someone from the organization stops their access
  at once.
