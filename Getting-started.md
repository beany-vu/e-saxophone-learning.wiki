# Getting started

Everything runs in Docker. There is no Go toolchain or Node install to arrange, and the project
assumes you have not got either.

## Requirements

- Docker (on Windows, Docker Desktop with WSL integration enabled for your distro)
- **Chrome or Edge** if you want the USB cable. Firefox and Safari do not implement Web MIDI, and
  no amount of configuration changes that. Microphone mode works in any modern browser.
- An electronic saxophone. Built and tested against a Yamaha YDS-120; anything that sends MIDI
  note-on should work, the YDS-150 included, though only the 120 has actually been played against
  it. Microphone mode does not care what makes the sound.

## Run it

```bash
git clone https://github.com/beany-vu/e-saxophone-learning.git
cd e-saxophone-learning
cp .env.example .env      # optional: the defaults work for local use
docker compose up -d --build
```

Then open <http://localhost:3000>.

Never start the API or the frontend directly. They expect the database and each other on the
compose network, and the frontend proxies `/api/*` to the API server-side, which is what keeps the
session cookie same-origin.

## Make an account

Practice history belongs to an account, so make one: **Log in**, then the button on the right of
the form switches it to sign-up. Password must be at least 8 characters. Nothing is emailed
anywhere; the account exists only in your own database.

Without an account the app still works as a live monitor and a fingering chart. It just cannot
save anything.

## First five minutes

1. **Monitor**: get the instrument heard. See [Connecting your instrument](Connecting-your-instrument).
2. Play a few notes and watch them appear, with the fingering and the pitch.
3. **Learn**: pick *First five notes*, press Practise, play what it asks for.
4. Press **Save attempt** when you are done, and look at **Progress**.

## Everyday commands

```bash
docker compose up -d --build       # start, or restart after a backend change
docker compose logs -f web api     # what the servers are saying
docker compose run --rm api-test   # Go tests
docker compose exec web npm test   # frontend tests
docker compose down                # stop, keeping the database
```

Frontend edits reload by themselves through a bind mount. Backend edits need
`docker compose up -d --build api`.
