---
name: figala-agency
description: Run a web agency's client work on Figala for Agencies (a free workspace) with the Figala MCP tools or the figala CLI. Covers clients and leads, a project per client, versions the client reviews in a private room, comments and requests, proposals and contracts with online signature, the launch that hands the project to the client, monthly reports and the agency's share. Use when the user is an agency or a freelancer on Figala, or mentions a client, a client room, a proposal, a contract, a version to share, a launch invitation or a monthly report.
license: MIT
---

# Client work on Figala for Agencies

First read the `figala` skill (the way in and sign-in). Tool names are MCP tools; the CLI command is in brackets. The agency
tools appear only when the organization is registered: if `agency_overview` is missing, the user registers at
`https://agencies.figala.dev`, or you run `figala agency register "<name>"` after they said yes. It is free and needs no card.

## 1. Three rules

1. **Nothing goes to a client without the user's yes.** `send_document`, `launch_project` and `manage_report` with `send` first
   return the recipient and the content (`will`) and send nothing. Show that to the user, then call again with `confirm: true`
   (CLI: `--yes`).
2. **The client reads what you write for them:** version names and notes, comments and replies, answers to requests, the messages in
   emails. Write in the client's language, politely, without internal remarks. Internal things go into
   `manage_client` with `note`.
3. **You cannot sign, pay or delete for good.** The user signs for the agency in the dashboard. Do not tell a client that a
   document is legally checked: the templates are a starting point, not legal advice.

## 2. What needs doing

`agency_overview` [`figala agency`] lists it, most important first: failed payments and deployments, documents to sign, requests, comments,
versions with changes asked for, new leads, reports to approve. Its views: `tasks`, `reports`, `forms`, `files`, `timeline`, `connections`,
`settings`, and `revenue` (only for owners and admins).

## 3. A new client, from the first message to the contract

1. `manage_client` `create` [`figala clients add "<name>" --email <address>`]. Fill in the legal name, the address and the
   contact when you have them: documents take them from here.
2. `list_documents` with `templates: true` [`figala documents templates`], then `manage_document` `create` with `client`,
   `template` and `items` [`figala documents create --client <c> --template "Website proposal" --item "Website=2400"`]. Prices
   are net, in cents over MCP.
3. Read `preview` in the result: `missing` (a variable without a value), `placeholders` (places in `[brackets]` you must fill in by
   changing `body_md`). Do not invent a value for a contract: ask the user.
4. `send_document` without `confirm`, show it, then with `confirm: true` [`figala documents send <number>`, then `--yes`].
5. After sending, the text cannot change. To correct it: `send_document` `void`, `manage_document` `duplicate`, edit, send.

The stage of the client moves by itself with these steps.

## 4. Build and show

1. `manage_client_project` `create` with `client` and `name` [`figala clients new-project <client> "<name>"`]. Then deploy into it
   as usual with its slug (skill `figala-deploy`).
2. When it is live and you have looked at it: `share_version` with a `name` and a `note` [`figala share "<name>" --note "<text>"`].
   The result has `room_url`: give it to the user, no email goes out.
   For pins that stay on their element, put the one-line review script into the site's `<head>`; it is in
   `https://figala.dev/docs/agencies/clients.md` under "Pins that stay on their place".
3. The feedback: `list_client_projects` with `project` [`figala share comments`] gives each comment with its page, device and
   place. Fix them, deploy, check, share the next version, then `manage_comment` `add` with `reply_to` and `resolve` each one.
   Resolve a comment only when its change is live.
4. `share_version` `present` with an earlier number puts that version live again without a build. If the result has
   `migration_between: true`, the database has changed since and does not go back: tell the user first.

## 5. Launch

1. `list_client_projects` with `project` shows the checklist [`figala launch check`]. Fix what is `open`; `after_launch` comes with the
   launch (custom domain, payment method). Items are measured, you cannot tick them.
2. `launch_project` without `confirm`, show the recipient and the open points, then with `confirm: true`
   [`figala launch send`, then `--yes`]. It needs the `admin` scope.
3. The client signs in, orders the Pro plan (12 € a month, net) and gets the project in their own organization, without downtime.
   Do not promise another plan or price.
4. Afterwards the project is in the list with `client` and `organization`; the project tools work on it as before. Members, billing
   and deleting stay with the client (`agency.not_allowed`): the client does those in their dashboard.
5. Now connect the custom domain (`add_domain`, `domain_status`) and give the user the DNS records.

## 6. Every month

- `agency_overview` with `view: "reports"`: `manage_report` `update` with a `note` of one or two sentences about what was done, then
  `send`. The numbers are measured; do not add your own. What was not measured is in `missing`.
- Requests from clients: `agency_overview` with `view: "tasks"`; do the work, then `manage_task` `update` with `status: "done"` and a
  `reply`.

## 7. Errors

| Code | What to do |
|---|---|
| `agency.not_registered` | the organization is not an agency yet (see the top), or the wrong organization is active (`whoami`) |
| `agency.invalid` on sending | something is missing in the document: `missing` in the result, or `preview` in `list_documents`, says what |
| `agency.daily_limit` | the emails of today are used up (20 a day before the first paying client, then 200); use `link_only: true` and let the user pass on the link |
| `agency.not_allowed` | the client has to do it |
| `billing.payment_required` | too many projects in the making (5, and one more per paying client), or the action needs Pro: launch first |

Documentation: `https://figala.dev/docs/agencies.md`.
