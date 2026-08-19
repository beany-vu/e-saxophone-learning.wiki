# Connecting your instrument

Two ways in, switchable on the **Monitor** page. They cannot run at once, and the reason is
physical rather than technical: the YDS-120's speaker is silent in the mode that sends MIDI.

## USB MIDI, the accurate one

The instrument reports every note directly, with its velocity, and nothing is guessed.

1. **Put the instrument in MIDI controller mode.** Press VOICE up or down until the display reads
   **CtL**, past A, S, T, b, C and U. Hold Fn with VOICE to jump a whole group at a time. The
   YDS-120 only sends MIDI on CtL, and **its speaker is silent there**.
2. **Use a data cable.** USB-A to micro-B, under 3 m. The manual says not to use a USB 3.0 cable,
   and a charge-only cable will never work no matter what you do in the browser.
3. Cable into the **USB TO HOST** port, instrument switched on.
4. Close anything else using the device: the Yamaha app, any DAW. MIDI devices do not share well.
5. Press **Rescan** in the browser. No page reload needed.

If the browser is Firefox or Safari, stop here: they do not implement Web MIDI. Use Chrome or Edge,
or use the microphone.

## Microphone, the no-cable one

The computer listens to the instrument's speaker and works out the pitch from the sound, using
autocorrelation (NSDF). Less exact, and good enough to score notes.

- **Unplug the headphones.** The built-in speaker has to be sounding.
- **Not on CtL.** The speaker is silent in MIDI controller mode, so pick a normal voice such as
  A.01.
- Turn the instrument volume up and sit near the microphone.
- The page must be on `localhost` or HTTPS. Microphone access needs a secure context, and so does
  Web MIDI.

Two things worth knowing about microphone mode. The app mutes its own scoring while it plays a
demo, so it does not mark its own playback as your playing. And a note has to be held briefly
before it counts, because a pitch reading is not yet a note.

## Why the note names look wrong

An alto saxophone is a transposing instrument. Play a written G and a B flat comes out. The app
shows both: the **written** note you are fingering, and what it **sounds** as in concert pitch.

The transposition follows the voice selected on the instrument, not the app, which is why the
Monitor page names the voice it is assuming and lets you correct it. If everything reads a fixed
number of semitones out, that is the setting to look at rather than a bug.
