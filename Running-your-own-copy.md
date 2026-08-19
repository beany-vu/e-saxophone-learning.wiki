# Running your own copy

The production stack is a second compose file, `docker-compose.prod.yml`, with its own project name
so its database volume can never be caught by a `docker compose down -v` in development.

```bash
docker compose -f docker-compose.prod.yml up -d --build
```

What it runs: Postgres with **no published port** (reachable only inside the network), the Go API
and the Next.js server bound to `127.0.0.1` only, and a **Cloudflare tunnel** making an outbound
connection so nothing has to be port-forwarded. The public hostname to service mapping lives in the
Cloudflare dashboard, not in this repository.

Both application containers carry an `autoheal` label, because Docker only marks a failing
container unhealthy: it never restarts it.

## Deploying from GitHub

`.github/workflows/deploy.yml` runs on **push to main**, entirely on a self-hosted runner. It runs
the Go tests against a throwaway database and the frontend tests and build in throwaway containers
*first*, so a red test stops the deploy before production is touched, then builds, swaps the
containers and waits for both to answer.

`scripts/setup-runner.sh <registration-token>` registers the runner as a systemd service.

Two things it does that are worth copying into your own projects:

- **It refuses a runner that does not exist.** Every job is checked for `self-hosted` before
  anything else runs. A job asking for a GitHub-hosted runner on an account that has none does not
  fail, it never starts, and the deploy silently does not happen.
- **It says what shipped.** Each deploy publishes a dated release listing the commits since the
  last one, in the run summary and as a GitHub release. Failing to publish does not fail a healthy
  deploy.

## The first admin

Set `ADMIN_EMAIL` and that account can manage the others: list every account with how much it has
practised, promote or demote an admin, set a password for someone locked out, and delete an account
with its history.

It is applied **twice**, at start-up and at signup, so it works whichever order the deploy and the
signup happen in. On a fresh database the account usually does not exist yet when the server boots.

An admin cannot demote or delete itself. The page you would undo that from is the page you would
lose.

Leave it empty and the server has no admin at all, which is the right default for a copy that does
not need one. To make one by hand instead:

```sql
UPDATE users SET is_admin = true WHERE email = 'you@example.com';
```

## Database schema

There is no migration tool and no migration step. The API applies `backend/schema.sql` at start-up,
and every statement is `CREATE TABLE IF NOT EXISTS` or `ADD COLUMN IF NOT EXISTS`, so a deploy that
restarts the API brings the schema forward on its own.

The limit of that approach, stated so it is not discovered the hard way: it handles additions.
Renaming or dropping a column would need a real migration, which this setup does not have.

## Backups

There are none built in. `pg_dump` from a cron job on the host is the missing homework.
