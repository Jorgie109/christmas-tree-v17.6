# christmas-tree-v17.6 🎄

A single-file, dependency-free Christmas tree built with Canvas 2D.

## Live

GitHub Pages: `https://<your-username>.github.io/christmas-tree-v17.6/`

## What's inside

- **Particle cone tree** — ~1500 foliage points + 980 spiral light bulbs + 38 ornaments, projected in a rotating 3D-ish space
- **Additive glow rendering** — pre-rendered radial-gradient sprites for cheap bloom
- **Night sky** — layered gradient, drifting aurora, twinkling stars, background bokeh
- **Snowfall**, ground halo and a pulsing 5-point star topper with animated rays
- **Interaction** — drag to rotate (with inertia), click / tap to fire a sparkle burst
- **Responsive** — particle counts and geometry adapt to small screens, HiDPI aware

## Usage

Open `index.html` directly, or serve the folder with any static host:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

No build step, no external CDN, no network requests.

## Files

```
index.html     # the whole page: HTML + CSS + JS inline
```

## Notes

- Browsers block `file://` in some sandboxed contexts; opening through a local server or GitHub Pages is recommended.
- Everything is drawn per frame; a GPU-accelerated browser gives the smoothest result.

Merry Christmas 🎁
