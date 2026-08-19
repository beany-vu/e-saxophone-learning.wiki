# Contributing

Issues and pull requests are welcome at
[github.com/beany-vu/e-saxophone-learning](https://github.com/beany-vu/e-saxophone-learning).

Two things make a change easy to accept: **run the tests**, and **keep the setup docker-only**.
Nothing here assumes a Go toolchain or a Node install on the host, and a change that requires one
makes the project harder to pick up.

```bash
docker compose run --rm api-test           # Go tests
docker compose exec web npm test           # frontend tests
docker compose exec web npx tsc --noEmit   # typecheck: next dev does NOT do this
```

## Where things live

| Path | What |
|---|---|
| `backend/` | one Go package: routing, auth, practice, admin, plus `cmd/mcp` |
| `backend/schema.sql` | the whole schema, applied at start-up, idempotent |
| `backend/openapi.json` | hand written, and a test compares it against the routing table in both directions |
| `frontend/app/` | one directory per route |
| `frontend/lib/` | the parts worth testing without a browser: fingerings, curriculum, pitch, timing, i18n |
| `frontend/components/` | the fingering chart, the staff, the piano, the nav |
| `frontend/hooks/` | MIDI, microphone, the shared note store, melody playback |

## Good first changes

**Add a fingering.** `frontend/lib/fingerings.ts`. Six notes at the extremes of the instrument's
range have no grip yet, and the palm keys are the gap. One rule: a wrong fingering in a chart a
beginner trusts is worse than an honest gap, so only add what you can verify against the manual.

**Add a warm-up or a song.** `frontend/lib/curriculum.ts`. Notes, beats, optional words, and
phrases so a long piece can be drilled a line at a time. Public domain melodies only.

**Improve a translation.** One file per language, `frontend/lib/i18n.<lang>.ts`. The tests hold
every language to exactly the English keys, refuse an empty string, and refuse a file that is
mostly untranslated English, so a missing key fails rather than silently falling back.

## House style

The logic worth testing goes in `lib/` as plain functions, tested without React, and the page
wires it up. The timing rules for playing in time, the drill ranges for weak spots and the course
date arithmetic are all built this way; it is why they can be read at all.

Comments explain **why**, not what. Several of them exist because the obvious version was tried
first and was wrong.
