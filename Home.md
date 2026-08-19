# e-Saxophone Learning

A practice tool for electronic saxophones, built for and tested on the **Yamaha YDS-120**. The
browser listens to every note you play, over the USB cable or through the microphone, scores what
you played against what was asked for, and keeps a practice history per account.

Not affiliated with, endorsed by, or connected to Yamaha. The instrument is named here only to say
what the app works with.

## What it is for

Learning to play, not managing a music library. Everything in it exists to answer one of three
questions:

| Question | Where it is answered |
|---|---|
| Is the instrument being heard at all? | [Connecting your instrument](Connecting-your-instrument) |
| What should I practise today? | [Practising](Practising) |
| Am I actually getting better? | [Progress and your data](Progress-and-your-data) |

## Start here

- **[Getting started](Getting-started)**: run your own copy, one command
- **[Connecting your instrument](Connecting-your-instrument)**: USB MIDI, or the microphone and no cable
- **[Practising](Practising)**: the 20 week course, the trainer, playing in time, drilling the hard bars
- **[Scales and composing](Scales-and-composing)**: the scale trainer, and writing your own tunes
- **[Progress and your data](Progress-and-your-data)**: your history, the API, and letting an assistant read it
- **[Running your own copy](Running-your-own-copy)**: production, from a laptop to a domain
- **[Configuration](Configuration)**: every setting, and what happens if you leave it empty
- **[Contributing](Contributing)**: where things live, and what makes a change easy to accept
- **[Troubleshooting](Troubleshooting)**: it hears nothing, it rejects your password, it says the wrong note

## What it does not do

Stated plainly, so nobody wastes an evening looking for it:

- It cannot see which **keys** you pressed. The instrument sends a note number over MIDI, not key
  states, so the app shows the fingering *for the note it heard*.
- It cannot judge your **intonation** on the YDS. A digital instrument is in tune by construction,
  and MIDI carries no pitch deviation at all. Microphone mode measures pitch properly, which only
  becomes interesting pointed at an acoustic saxophone.
- It cannot hear your **embouchure**, your air support or your tone. A note is either the right
  note or not.
- It does not teach **articulation** yet, beyond one tonguing warm-up.

Free and open source under the MIT licence:
[github.com/beany-vu/e-saxophone-learning](https://github.com/beany-vu/e-saxophone-learning).
