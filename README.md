# christmas-tree-v17.6 🎄

A single-file, dependency-free Christmas tree built with Canvas 2D.

## Live

https://jorgie109.github.io/christmas-tree-v17.6/

## What's inside

- **Auto-rotating particle cone tree** — ~1550 foliage points, 1000 spiral bulbs, a golden bead garland, 42 baubles and 74 cross-shaped sparkles
- **Flashing photo frames** — 5 small polaroid-style photos fade/flash in and out on the tree surface, rotating with the tree
- **Auto fireworks** — a burst fires every 1.6–3.2 s without any interaction; clicking also fires one at the pointer
- **Background music** — plays `assets/music.mp3` if present; otherwise falls back to a built-in Web Audio music box (original D–Bm–G–A winter loop, no external files)
- **Night sky** — layered gradient, drifting aurora, twinkling stars, background bokeh, large soft snowfall
- **Additive glow rendering** — pre-rendered radial-gradient sprites for cheap bloom
- **Responsive** — particle counts, photo count and geometry adapt to small screens, HiDPI aware

## Usage

Open `index.html` directly, or serve the folder with any static host:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

No build step, no external CDN, no network requests (photos are inlined as base64).

## Files

```
index.html                    # the whole page: HTML + CSS + JS + inlined photos
assets/music.mp3              # optional, drop your own track here to override the built-in music
```

## Customising

- **Music**: put an audio file at `assets/music.mp3`. If it loads, it loops automatically; if it fails, the built-in music box plays instead.
- **Photos**: the `PHOTOS` array near the top of the inline script holds base64 data URIs. Replace the entries with your own base64 JPEG/PNG to show your own photos.
- **Rotation speed**: `rot += 0.16 * dt;` in `frame()`.
- **Firework cadence**: `nextFire = t + rnd(1.6, 3.2);` in `autoFireworks()`.

## Notes

- Music and photos start on the first user gesture (browsers block autoplay with sound).
- Everything is drawn per frame; a GPU-accelerated browser gives the smoothest result.

Merry Christmas 🎁
