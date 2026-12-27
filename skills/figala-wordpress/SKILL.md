---
name: figala-wordpress
description: Build and run a WordPress site on Figala Sites (hosting for WordPress) with the wordpress tool of the Figala MCP server (WP-CLI in the site's own container). Covers starting the site from the wordpress template, the first setup, content, menus, plugins and themes, options, users, search-replace, export, the edge cache and its purge, email, updates and the limits. Use when the user asks to create, change or look after a WordPress site on Figala.
license: MIT
---

# WordPress on Figala Sites

First read the `figala` skill (sign-in, the steps that need the user, the rules). The names below are tools of the Figala
MCP server. "Plugin" here always means a WordPress plugin on the user's site.

## 1. Start the site

- `deploy` with `template: "wordpress"` into a Pro project. It deploys
  WordPress with MariaDB, a 4 GB volume, a real cron, email and the edge cache. It goes live in 1-2 minutes.
- The site starts **private**: only members of the organization can open it, after Figala sign-in, because the first
  visitor of a fresh WordPress becomes its admin. Finish the setup, ask the user, then make it public with
  `set_protection` `none`.
- The setup without a browser: `wordpress` with WP-CLI's first-setup command of the `core` group, with the address, the title, the
  admin's user name and email, and without sending the email. WP-CLI prints a generated password once. This is the only password you pass on: the user changes it after the first sign-in.

## 2. The wordpress tool

- `args` are the words after `wp`: `["post","list","--post_type=page","--format=json"]`. The call runs a one-off job
  (10-40 s) with the site's database and files and returns the output; if it is still running, call again with `job_id`.
- Every WP-CLI command works, plugins' own commands too (`wp redis`, `wp wc`, …), except the ones that run custom PHP or
  open a console, and the `db`, `config`, `cli`, `package` and `server` groups; the error names the refused command. The
  site's database access belongs to Figala and never comes back.
- Prefer `--format=json` for lists, and `--porcelain` when you only need the new id.
- `search-replace` first with `--dry-run`, then without it.

## 3. Pages, the menu and the footer (block theme)

- A page with its content in block markup:
  `["post","create","--post_type=page","--post_status=publish","--post_title=Menu","--post_name=menu","--post_content=<!-- wp:paragraph --><p>…</p><!-- /wp:paragraph -->","--porcelain"]`.
  One argument holds up to 32 000 characters, so a whole page fits in one call.
- The default theme, Twenty Twenty-Five, is a block theme: the menu is a `wp_navigation` post
  (`["post","create","--post_type=wp_navigation","--post_status=publish","--post_title=Main menu","--post_content=<!-- wp:navigation-link {\"label\":\"Menu\",\"type\":\"page\",\"id\":<page id>,\"url\":\"/menu/\",\"kind\":\"post-type\"} /-->…","--porcelain"]`);
  the header's navigation shows it.
- **Its footer has eight placeholder links** (Blog, About, FAQs, Authors, Events, Shop, Patterns, Themes, all pointing
  to `#`). Replace the footer part in this order, so that the last step purges the edge cache:
  1. `["post","create","--post_type=wp_template_part","--post_name=footer","--post_title=Footer","--post_status=draft","--post_content=<!-- wp:group {\"tagName\":\"footer\"} -->…<!-- /wp:group -->","--porcelain"]`
  2. `["post","term","set","<id>","wp_theme","twentytwentyfive"]` and `["post","term","set","<id>","wp_template_part_area","footer"]`
     (for another block theme: its slug from `["theme","list","--status=active"]`)
  3. `["post","update","<id>","--post_status=publish"]`: publishing purges the cache; setting terms alone does not.
  `--tax_input` does not work from WP-CLI (its JSON stays a string). A classic theme uses `menu create` and
  `menu location assign` instead.

## 4. Plugins and themes

- From the wordpress.org directory: add it by its slug with WP-CLI and activate it in the same call. The tool checks the directory
  first: a closed plugin is refused, one that has not been updated for two years comes back with a warning (suggest a
  maintained alternative).
- One that is not in the directory (a ZIP file): the tool asks the user to confirm, because it gets full access to the
  site. Do not do it without asking.
- Plugins and themes update themselves (minor core updates too). The file editor in the admin is off.

## 5. Speed: the edge cache

- Pages for visitors who are not signed in are served from Cloudflare's edge (tens of milliseconds); signed-in users,
  the admin, the login page, the REST API, the cart and the checkout always go to WordPress.
- After a change that shows on the site (a published post or page, a menu, a theme, a plugin, the site title, an
  approved comment) the site purges its own cache: the change is visible within about half a minute. Nothing to do.
- A dynamic page served by WordPress takes about 0.1-0.3 s; keep heavy page builders and many plugins in mind.
- An object cache (Valkey + Redis Object Cache) made a small site slower on Figala (measured: 147 → 194 ms). Only for a
  large site with many plugins, and only if a measurement before and after shows it helps: add a `cache` worker with the
  `valkey/valkey` image and port 6379 to figala.toml, `WP_REDIS_HOST` = `cache` in `WORDPRESS_CONFIG_EXTRA`, then
  add and activate the plugin `redis-cache`, and call `["redis","enable"]`.

## 6. Email

- WordPress sends through Figala's mail gate (port 465, TLS). Until the user adds a sending domain (`mail_setup`,
  `mail_dns_status`), mail goes only to the team's verified addresses. The mail log: `mail_log`.

## 7. Limits

- One upload request: at most 100 MB; a request: at most 125 s.
- Password guessing on the login page is slowed at the edge (more than 5 tries in 10 s from one address are blocked
  for 10 s).
- Backups: the database daily, the volume hourly (`database_status`).

## 8. Backup before every change, and undo

- Before every command that changes something, the tool backs up the site by itself (the database tables and the plugins
  and themes; the newest 10 are kept). The output starts with `Success: Backup <id> saved.`
- The backups: `["figala","backups","--format=json"]`.
- Undo the last change: `["figala","restore","--last"]`; an older one: `["figala","restore","<id>"]`. It asks the user to
  confirm, because everything changed since that backup is replaced, visitors' comments and orders too. The current state
  is backed up first, so a restore can be undone the same way. The edge cache is purged after it.
- Before a bigger change (a new theme, several plugins at once) tell the user what you will do; if it goes wrong, restore.
