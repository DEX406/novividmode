# Screen Tester

A zero-dependency, single-file web tool for testing and calibrating displays.
It renders a series of full-screen test patterns at exact device-pixel
resolution — no scaling, no chrome, nothing to contaminate the measurement.

Useful for checking uniformity, backlight bleed, panel tint, native
resolution, scaling artifacts, gamma, black/white clipping, near-black
separation, per-channel banding, and dithering.

## Live patterns

| # | Pattern | What it checks |
|---|---------|----------------|
| 1 | Split field `0 \| 255` | Left/right uniformity, backlight bleed, panel tint match |
| 2 | 1:1 pixel checkerboard | Native resolution, scaling, subpixel and response (must pass before trusting the gamma slide) |
| 3 | Gamma match | Effective display gamma — a 1px checker averages 0.5 linear light; adjust the solid stripes until they blend |
| 4 | 8-step greyscale | Coarse gamma / crush check |
| 5 | 16-step greyscale | Black + white clipping, near-black separation |
| 6 | Quadrants 15 / 25 / 50 / 75 % | sRGB code-value patches with linear luminance shown |
| 7 | RYGMBC · black → colour → white (16 steps) | Per-channel value + highlight ramp: black up to the pure primary at 50%, then desaturating to white at 100% — banding and highlight rolloff |
| 8 | RYGMBC · desaturated → colour (16 steps) | Per-channel saturation ramp: fully desaturated (white) to the pure colour — tint reproduction and near-white separation |
| 9 | RYGMBC · continuous | One 8-bit value per device-pixel column, black → colour; wide bands reveal panel dithering |
| 10–15 | Full-field solids · R Y G M B C | One solid colour per slide (red, yellow, green, magenta, blue, cyan) — dead/stuck pixels, colour uniformity, panel tint |
| 16 | Motion smear · spinning spokes | A ring of 8 red spokes spins; a green ring is drawn where the red one was *lag* ms ago (lag defaults to one measured frame). Adjust spin speed and lag until the green ring caps the red smear tail — the lag then reads out your panel's smear/response time in ms |

## Controls

**Keyboard**

| Key | Action |
|-----|--------|
| `→` / `Space` / `PageDown` | Next pattern |
| `←` / `PageUp` | Previous pattern |
| `↑` / `↓` | Adjust gamma value (Gamma match slide) · fine-adjust lag ±0.1 ms, with `Shift` ±1 ms (Motion smear slide) |
| `Home` / `End` | First / last pattern |
| `1`–`9` | Jump to pattern |
| `L` | Toggle the on-screen labels (HUD) |
| `F` | Toggle fullscreen |

**Touch / mouse**

- Tap the on-screen edge buttons to move between patterns.
- On the Gamma match slide, drag the slider to adjust the reference value.

## Notes on accuracy

- The canvas is sized to `innerWidth × devicePixelRatio` so one canvas pixel
  maps to exactly one device pixel — patterns like the 1:1 checkerboard and the
  continuous colour ramp are only meaningful at that mapping.
- Labels are drawn inside the patch they describe, with no surrounding UI, so
  nothing bright or dark leaks into the area you're evaluating. Press `L` to
  hide them entirely for a clean field.
- For the gamma slide, step back from the screen or squint until the striped
  and checkered regions merge. The sRGB target is code value **188**; a pure
  2.2 gamma target is **186**.

## Deploy on Vercel

This is a static site — a single `index.html` with no build step.

**One-click (Git):**

1. Push this directory to a GitHub/GitLab/Bitbucket repository.
2. In the [Vercel dashboard](https://vercel.com/new), import the repository.
3. Leave every setting at its default (Framework Preset: **Other**, no build
   command, no output directory) and click **Deploy**.

**From the CLI:**

```bash
npm i -g vercel
vercel        # preview deployment
vercel --prod # production deployment
```

`vercel.json` enables clean URLs and sets a couple of conservative response
headers; no other configuration is required.

## Local preview

Because it's a single static file, just open `index.html` in a browser, or
serve the directory with any static server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Project layout

```
.
├── index.html    # the entire application (HTML + CSS + JS)
├── vercel.json   # static-site config: clean URLs + response headers
├── .gitignore
└── README.md
```
