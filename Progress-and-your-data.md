# Progress and your data

## The Progress page

Everything you have saved:

- lifetime totals: sessions, notes played, time spent
- **which notes you play least**, as a heatmap across the instrument's range, which is usually more
  honest than accuracy about where the gaps are
- per item: how many times, best accuracy, total time, when last played
- the last ten sessions
- where you are in the course

Best accuracy, not average, is deliberate. A practice log should show what you have proved you can
do, not punish you for the attempt where you were sight-reading it.

## It is your data, including outside this app

Every endpoint is described in OpenAPI, served at `/api/openapi.json` and readable in the browser
at **/api-docs**. Nothing about the practice history is private to the frontend: it is your
account, your sessions, and a documented way to read them.

## Letting an assistant read it

The repository ships an **MCP server** so an AI assistant can see how practice is going and give
feedback on it. Four read-only tools:

| Tool | What it answers |
|---|---|
| `practice_summary` | totals, and per item how it has gone |
| `recent_sessions` | the last few runs |
| `weak_notes` | the notes played least, and least well |
| `course_status` | which week you are in and what is left |

Read-only on purpose. An assistant reading your practice history is useful; an assistant writing to
it is a way to end up with a history that never happened.

It logs in as an account you configure, so point it at the account you actually practise under:

```bash
docker compose run --rm -T mcp
```

See `.env.example` for `YDS_EMAIL` and `YDS_PASSWORD`.

## Where it is stored

Postgres, in a Docker volume, on whatever machine you ran it on. Development and production use
**separate volumes with different project names**, which is why an account made locally cannot log
in to a deployed copy, and why `docker compose down -v` in development cannot touch production.
