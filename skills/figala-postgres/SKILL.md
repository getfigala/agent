---
name: figala-postgres
description: "Add and use a database on Figala (Postgres, also MariaDB and Valkey): create it, connect the app through the DATABASE_URL reference, run migrations, query it read-only, open a local tunnel, and restore from backup to a point in time. Use when the user needs a database for a Figala app, asks about tables or data, a migration, a connection string, or a restore."
license: MIT
---

# Databases on Figala

## 1. Create

- `add_database` (`figala db create`). Default: Postgres 18 named `db`. `engine` can be `mariadb` or `valkey`; `extensions`
  (Postgres only) from the allowed list: pgvector, postgis (and postgis_topology, postgis_raster), pg_trgm, citext,
  uuid-ossp, pgcrypto, hstore, unaccent, ltree, btree_gin, btree_gist, and a few more (the error lists them).
- It takes a minute or two: `database_status` with `wait_seconds: 50` until `ready`.
- Or declare it in `figala.toml`:

```toml
[databases.db]
engine = "postgres"
extensions = ["pgvector"]
```

## 2. Connect the app

- When the environment has no `DATABASE_URL` yet, it gets the reference `${{db.DATABASE_URL}}` (secret). Otherwise set
  it yourself: `set_env` with `variables: { DATABASE_URL: "${{db.DATABASE_URL}}" }`. Postgres also offers the
  standard `PG*` variables of libpq and `DATABASE_URL_DIRECT` as `${{db.<KEY>}}`. With the connection
  pooler on (`pool = true`), `DATABASE_URL` goes through it (transaction mode) and `DATABASE_URL_DIRECT` stays direct:
  use the direct one for migrations.
- Deploy again so the app gets it. The database is reachable only from the project's own services, over TLS.
- Never print or ask for the password.

## 3. Migrations

- Best: `predeploy` in `figala.toml` (`predeploy = "npm run migrate"`). It runs once before the new version takes over;
  if it fails, the old version keeps running.
- Once, by hand: `run_job` with `command` (`figala job run -- npm run migrate`).
- From the user's machine through a tunnel: `figala run -- <command>` runs a local command with the project's
  variables, `DATABASE_URL` pointing to a local tunnel.

## 4. Look at the data

- `query_database` with `sql` (and `params` for `$1`, `$2`, …): read-only, row limit, time limit. It cannot change data.
- An interactive shell for the user: `figala db shell` (psql through a tunnel, no public access needed);
  `figala db connect` gives a local port for a GUI tool.

## 5. Backups and restore

- Postgres is backed up continuously to EU storage; `database_status` shows the earliest restorable time.
- `restore_database` with `target_time` (RFC 3339) restores into a **new** database; the current one keeps running.
- When the restore is ready, the user checks it and swaps it in (dashboard, or `figala db swap <restore id>`). Swapping is
  the user's decision: ask, never do it on your own.

## 6. Limits

The plan sets the size (memory, storage) and the engines: the free plan has Postgres only (256 MB, 500 MB of data, it sleeps with the app, a daily backup kept 3 days); Pro and Business also MariaDB
and Valkey (on Business the databases share the memory and storage of the organization). `https://figala.dev/pricing.md` lists them.
