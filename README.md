# BOUNCE SYNTH — Draw Lines, Play Music

A generative physics sequencer in a single HTML file. Draw glowing lines;
balls drop from the emitter in tempo, bounce off your lines, and sing.

- **Zero dissonance** — pitches are locked to a scale (Pentatonic / Dreamy
  Lydian / Japanese Hirajoshi / Minor), so anything you draw sounds good.
- **Line length = pitch** — short lines ring high like a music box, long
  lines hum low. The note name shows while you draw.
- **3 line types** — NORMAL (cyan, music box), BOOST (neon pink trampoline,
  pluck), PASS (green sensor the ball falls through, pad chord).
- **Real physics** — segment-circle collision with vector reflection,
  trails, ripples, vibrating strings.
- **Sound** — Web Audio synthesis only, with tempo-synced ping-pong delay
  and a generated-impulse reverb. No audio files.
- **Share as URL** — your whole stage (lines, emitter, scale, BPM, gravity)
  is packed into the link hash. Open it and your machine plays itself.

Controls: drag to draw · drag the emitter sideways · double-tap or ERASE to
delete · right-click erases · BPM 60–140 · GRAVITY slider.

Open `index.html` in any browser. No build, no dependencies.
