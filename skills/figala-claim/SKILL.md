---
name: figala-claim
description: Deploy an app to Figala before the user has an account, then hand it over with a claim link. The deployment is private until claimed, lives one hour without a claim, and the link works for 15 minutes. Use when the user wants to try Figala without signing up, when figala whoami says nobody is signed in, or when a deploy result contains claim_url.
license: MIT
---

# Deploy before sign-in, then claim

A folder can be deployed with nobody signed in. The app runs at its own address, but only the person who claims it can
open it. Without a claim it is deleted after one hour.

## 1. Deploy

- Local MCP: `deploy` (no sign-in needed). The result has `deployment_id`, `url` and `claim_url`.
- CLI: `figala deploy --json`. The sandbox token goes into `.figala/`, which has its own `.gitignore` (it is not
  committed). Then `figala claim --json` gives the `claim_url`.
- Wait with `deployment_status` (`wait_seconds: 50`) until `live`.

Limits before sign-in: a small app and a small Postgres database, no custom domain, no email, a daily limit per network
address. Sign in for more (`figala login`). A `figala.toml` applies within the same limits from CLI 0.3.0 (one service,
one Postgres, variables); `config.warnings` in the result lists what waits for the sign-in. Tell the user about those.

## 2. Hand it over

1. Give the user `claim_url` exactly as it came, and say what it does: it opens Figala, they sign in (GitHub), check
   where the request came from, and accept. The app then moves into their own account.
2. The link works for 15 minutes and only once. A new one (`figala claim`) cancels the previous one. Do not create a
   link before the user is ready to open it.
3. `figala claim --wait` waits until the user has claimed it. `figala claim --status` only reads the state
   (`active`, `claimed`, `expired`).
4. Never open the link yourself, never send it to anyone else: whoever accepts it gets the app.

## 3. After the claim

- The sandbox token stops working. The CLI is not signed in by the claim: run `figala login` (it prints a link for the
  user), then continue with the normal skills.
- The project now belongs to the user's personal organization as a free project (no card; it counts toward the user's 3
  active free projects). It goes public by itself after a short content check. On the claim page the user can choose its
  address (`<name>.figala.app`); the old `sb-` address redirects for 30 days. Later `figala rename <name>` changes it
  (once every 30 days).
