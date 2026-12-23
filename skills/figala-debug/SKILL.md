---
name: figala-debug
description: Find out why a Figala deployment failed or an app misbehaves, fix it and deploy again, or roll back. Covers deployment_status, explain_failure, build and runtime logs, run_job and rollback, with the common causes (port, start command, memory, migrations, missing variables). Use when a Figala deploy fails, the app returns errors or does not start, or the user asks for logs or a rollback.
license: MIT
---

# Debug a Figala app

## 1. A failed deployment

1. `deployment_status` with the `deployment_id`: `failed` comes with `failure.code`.
2. `explain_failure` with the same `deployment_id`: the cause, the evidence lines from the log, and the fix. With the
   CLI, `figala deploy --json` puts the same explanation in its error output.
3. Fix the code or the configuration, deploy again, and wait with `deployment_status` (`wait_seconds: 50`).

A failed deployment never replaces the running version: the previous one keeps serving.

With a connected GitHub repository the failure is also a red commit status (`Figala: <project>/<service>`). If the user
wants an agent to open a pull request with the fix whenever a push fails to deploy, the ready GitHub Actions workflow is at
https://figala.dev/docs/fix-failed-deploys (the user sets it up; the page lists what it needs).

| `failure.code` | Usual cause | Fix |
|---|---|---|
| `build.step_failed` | the build command or dependency installation failed | read the build log; fix `package.json`, the lockfile or `build` in `figala.toml` |
| `build.oom`, `build.timeout` | the build needs more memory or time than the plan allows | lighter build, or a larger plan |
| `build.variables_unresolved`, `deploy.variables_unresolved` | a variable refers to a database, bucket or service that does not exist | `get_env`; create it, or fix the name in the reference |
| `deploy.crash_loop` | the app exits right after start | runtime log: missing module, wrong `start` command, a missing variable |
| `deploy.health_timeout` | the app does not answer on its port | listen on `PORT` and `0.0.0.0`; check `health` in `figala.toml` |
| `deploy.oom` | the app uses more memory than its size | fix the leak, or a larger `size` |
| `deploy.predeploy_failed`, `deploy.predeploy_timeout` | the `predeploy` command (migration) failed | run it by hand with `run_job` and read the output |
| `deploy.cron_invalid` | a cron service without a valid `schedule` or `command` | five-field UTC schedule and a `command` |
| `build.sandbox_*`, `deploy.objects_failed` | a Figala platform problem | deploy again later; if it repeats, tell the user to contact support |

## 2. Logs

- Build log of a deployment: `logs` with `deployment_id` (`figala logs --build`).
- Runtime log of a service: `logs` with `since` (`1h`, `30m`), `query`, `level`; oldest line first; pass `next_cursor`
  as `cursor` for older lines (`figala logs --since 1h -q error`).
- The log never shows secret variable values.

## 3. Run a command in the app's environment

`run_job` with `command` runs it once with the image and the variables of the live version, and returns the output
and the exit code (`figala job run -- <command>`). Use it for a migration, a seed or a check. If it is still running,
call `run_job` again with `job_id`.

## 4. Roll back

`rollback` (`figala rollback --yes`) returns to the previous live version: the image and the variables of that time.
Ask the user first. The database does not roll back: if a migration ran in between, the result says so.

## 5. When to stop

If the cause is a Figala platform problem, or the fix needs a decision from the user (a larger plan, a paid add-on,
deleting data), stop and tell the user what you found and what they need to decide.
