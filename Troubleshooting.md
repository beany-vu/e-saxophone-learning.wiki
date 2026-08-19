# Troubleshooting

## The browser sees no MIDI device

- **Firefox or Safari?** They do not implement Web MIDI. Chrome or Edge, or use the microphone.
- **Is the instrument on CtL?** The YDS-120 sends MIDI *only* in MIDI controller mode. Press VOICE
  until the display reads CtL.
- **Is it a data cable?** Charge-only micro-USB cables are common and look identical. The manual
  also says not to use a USB 3.0 cable.
- **Is something else holding the device?** The Yamaha app or a DAW will take it exclusively. Close
  them, then press Rescan.
- **Is the page on localhost or HTTPS?** Web MIDI needs a secure context.

## Microphone mode hears nothing

- **Headphones unplugged?** The built-in speaker has to be sounding.
- **Not on CtL.** The speaker is silent in MIDI controller mode. Pick a normal voice such as A.01.
- Volume up, and sit near the microphone.
- Browser audio "enhancements" (noise suppression, echo cancellation) will mangle pitch detection.
  The app asks for them to be off; some systems override that.

## Every password is rejected, including the right one

Almost always: **you are on a different database than the one your account is in.** Development and
production have separate volumes on purpose. An account made on `localhost` does not exist on your
deployed copy, and the reverse.

The login form deliberately answers `invalid email or password` for an unknown address as well as a
wrong password, so it cannot be used to find out who has an account. That protects you and hides
the cause from you at the same time. The tell is the status code: `401` means the credentials did
not match, while a database that is unreachable gives `500 login failed`.

Fix: sign up on that copy.

## The note names are all wrong by a fixed amount

That is transposition, not a fault. An alto saxophone is a transposing instrument, and the app
follows the **voice selected on the instrument**. If everything reads consistently out by the same
interval, correct the assumed voice on the Monitor page.

If a single note is out by exactly an octave, that is a real mistake and the trainer says so
explicitly: right note, wrong octave, which is the most common error on this instrument.

## It says I played a note I did not play

In microphone mode, check whether the app was playing a demo at the time. It mutes its own scoring
while it plays, but a loud room can still confuse pitch detection. Autocorrelation also tends to
report octaves too low, which is corrected for, though a very quiet note can still slip.

## Nothing deploys, and the Actions tab looks green

Two different things can be true at once. If your deploy runs show `startup_failure` with zero
seconds elapsed and no jobs, **no runner was available**: GitHub never dispatched the job. The green
runs above them are probably Dependabot, which runs on GitHub's own infrastructure and keeps
working precisely when your self-hosted runner is gone.

Check the runner on the machine that hosts production:

```bash
cd ~/e-saxophone-runner && sudo ./svc.sh status
```

## `npm install` or `go build` fails after a dependency update

Check whether the update raised a **major version or a toolchain requirement**. Dependency bots
group these in with routine updates, and both fail before any test runs:

- vite 8 wants `@types/node >= 22.12`; an older pin breaks `npm ci` with ERESOLVE
- Go refuses outright below the version in `go.mod`: *go.mod requires go >= 1.25.0*

The Go toolchain is written down in three places here: the API image, the test runner and the MCP
runner. All three need raising together.

## A change to the frontend does nothing

WSL bind mounts do not deliver inotify events, so the dev server polls instead
(`WATCHPACK_POLLING=true`). If it still looks frozen, restart the web container. Backend changes
always need `docker compose up -d --build api`.
