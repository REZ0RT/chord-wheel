# The Chord Wheel — Interactive Edition

An interactive web-based music-theory wheel built around a 24-slot minor ring, protruding diminished tabs, a draggable overlay, extension suggestions, and a progression builder & sequencer.

- **Live App:** https://rez0rt.github.io/chord-wheel/
- **Patreon (Offline HTML / Support):** https://www.patreon.com/c/REZ0RT

## Screenshots

![The Chord Wheel — Interactive Edition](./The%20Chord%20Wheel%20%E2%80%94%20Interactive%20Edition%20-%201.png)


## Features

- **Interactive Wheel & Overlay:** Left-drag to spin, scroll to zoom, right-drag to pan, toggle fullscreen, and switch between **Major**, **Minor**, and **Parallel Minor** modes.
- **Visual Themes & Overlay Styles:** Switch wheel palettes (**Pastel**, **Solid**, **Plain**) and overlay styles (**Frosted**, **Tinted**, **Clear**), plus optional extension hints.
- **Enharmonic Spelling Controls:** Inspect and toggle enharmonic pairs (such as `F°` / `E♯°`) with matching pitch-class playback.
- **Grand Piano Audio:** Uses `Tone.Sampler` (Salamander Grand Piano) when online, with a built-in Web Audio piano fallback offline.
- **Progression Builder & Sequencer:** Presets across Pop, Blues, and Jazz, plus a 16-step builder with BPM, loop, key lock, voicing styles, custom saves, and JSON import/export.

## How to Run Locally

Open `index.html` directly in a modern browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Notes

- Custom presets are stored locally in the browser (`localStorage`) with `try/catch` guards.
- Because this repository hosts the free web edition on GitHub Pages, the source in `index.html` is public; the Patreon page is for support and bundled/offline extras.
