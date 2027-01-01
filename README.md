# Simuduet

A harmonizer and duet partner for live instruments. Clip a mic on your horn (or any single-line instrument), play, and it answers in real time.

**Play it:** https://benmulhollandpsl.github.io/simuduet/ (Chrome recommended, headphones too)

## Modes

- **Reactive harmony.** Each note you play picks a chord that contains it and follows from the last one. Layers: voice-led chord pad (common tones held), bass, a harmony voice under you, a counter line in contrary motion, and a beat that follows your tempo. **Add 7ths** and **Add+** (slide between 9, 11 and 13) color the chords, with the added note taken from the current key.
- **Simuduet.** Voice 2 runs on its own eighth-note clock and picks its own notes. It sometimes leans into a clash on purpose, then gets out by step, by leading tone, by leaping to a chord tone, or by holding and waiting when its guess of your next note (learned from the intervals you play) would resolve it. It also echoes your phrases. A panel explains each choice.
- **Harmony pad.** Hold a note, then press a chord (or keys 1 to 7, 0 stops). It samples your tone, tunes copies to the chord and sweeps them in as a sustained arpeggio.

## Details

- Pitch detection: YIN on the Web Audio analyser, roughly 50 to 80 ms from attack to answer.
- Key guess: Krumhansl-Schmuckler profiles over what you've played, or lock a key.
- Transposition: horn in F (default), B♭, E♭, tenor sax, concert. Notes shown written or concert.
- No mic? Use the on-screen or computer keyboard, the demo phrase, or an audio file.
- One page (`index.html`) plus its font and picture in `assets/`. Plain Web Audio, no libraries or build step. Settings are kept in localStorage.
- Look: the layout of [Chunguscales](https://benmulhollandpsl.github.io/Chunguscales/), colored like a TI-82 on a lavender page, with a 5x7 calculator-style pixel font. `tools/make-font.py` draws the font; edit a letter there and re-run it.

## Deploy

`.github/workflows/pages.yml` publishes the repo to GitHub Pages on every push to `main`. One-time setup: Settings > Pages > Source: GitHub Actions.
