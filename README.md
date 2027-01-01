# Piano Sandbox

A playable 88-key piano with four famously hard pieces of sheet music, engraved on a grand staff.
One self-contained HTML file — no build step, no network requests. Open `index.html` (or the live
page) and play.

**Live:** https://brandonzjg-ctrl.github.io/piano-sandbox/

## What's inside

- **88-key piano** (A0–C8). Click or touch the keys — lower on a key plays louder; drag to glissando.
  Computer keyboard: `Z S X D C V G B H N J M` and `Q 2 W 3 E R 5 T 6 Y 7 U` map two octaves.
  `←` / `→` shift the octave, `Space` sustains, `Enter` plays/pauses the score, `Esc` pauses.
- **A real synth** (Web Audio, no samples): inharmonic partials tuned per key, hammer noise,
  per-partial decay, damper/pedal envelope, soft compressor. Chord detector (Cmaj7, F#m7b5 …) and a
  falling-note visualiser in free play.
- **Four hard scores, engraved live with OpenSheetMusicDisplay (MusicXML)**:
  1. Chopin — Étude Op. 10 No. 12 “Revolutionary” (C minor, 84 bars)
  2. Liszt — La Campanella, S. 141 No. 3 (G# minor, 145 bars)
  3. Chopin — Ballade No. 1 in G minor, Op. 23 (264 bars)
  4. Beethoven — Sonata No. 23 “Appassionata”, I. Allegro assai (F minor, 264 bars)

  Listen to the piece as performed (tempo map from the aligned MIDI), follow the amber bar highlight
  on the score, click a bar to seek, watch the keys light up, slow it down — or push it up — with
  the TEMPO slider (50–150 %), or turn Follow off and read at your own pace.
- **🔥 Fire mode** (`F`, or the Fire button in the bottom toolbar): adds a seat-temperature gauge.
  In a piece, press **Listen** and start playing — your first key press arms it (listening alone
  adds no heat). Missed notes and stray keys add heat, hits build a combo and cool you down:
  missing everything adds ~42 °/s, playing everything right cools ~9 °/s, so roughly 80 % accuracy
  is the break-even line whatever the note density. In free play, fast playing heats you and
  silence cools you. Reach 100 ° and **your butt catches fire** — layered flames, rising embers, a
  shaking screen, a whoosh and a banner — then it cools back to 48 ° after five seconds and disarms.
- **💨 Farts** (`A`, or the Fart button next to Fire): every press synthesises a new one on the fly —
  random pitch drop, flutter rate, length, distortion and the odd stutter, so no two are alike — and
  puffs a yellow-green gas cloud out of the keyboard. With Fire mode on, each fart also makes gas:
  **+14 °** on the seat gauge, enough to tip you over 100 ° and light the fire.
- **Extras**: metronome with beat dots + BPM, key labels toggle, sustain latch, volume, fullscreen,
  in-app help.

## Sources & credits

- Scores (MusicXML) and aligned performance MIDI from the
  [ASAP dataset](https://github.com/fosfrancesco/asap-dataset) (MuseScore-sourced scores,
  CC-licensed; performance-aligned by the ASAP authors). Public-domain compositions.
- Engraving in the browser by [OpenSheetMusicDisplay](https://github.com/opensheetmusicdisplay/opensheetmusicdisplay)
  3.0.0 (AGPL-3.0), inlined into the single HTML file.
- Everything else (synth, keyboard, visualiser, transport) is hand-written for this page.

## Rebuild

The local source is `template.html` + `build.py` + `assets/` (in `~/piano-sandbox/`); `build.py`
gzip+base64-inlines OSMD and the four MusicXML scores (plus precomputed note lists and measure
maps) into `index.html`. `index.html` is ready to serve as-is.

## Entry gate

The page opens with the same one-time entry gate as the hub (brandonzjg-ctrl.github.io): player
name, birthdate, parent/guardian's Gmail when under 13, the Valley Policies tick, then a 6-digit
seal code shown on the slip. `template.html` carries the gate (`<!-- sandbox-gate:start -->` right
after `<meta charset>`), so every rebuild via `build.py` keeps it. The card lives in `localStorage`
`sandbox-hub-card-v1`, shared with the hub and the other sandboxes on GitHub Pages.
