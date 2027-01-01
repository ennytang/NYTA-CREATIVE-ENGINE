# NYTA CREATIVE ENGINE

A single-file, offline image and video aesthetic engine. You feed it one flash-lit
photograph; it walks that frame through six visual movements and gives you back a
video plus one high-resolution still per movement.

No server, no build step, no install. One `.html` file that runs in Chrome.

![NYTA Creative Engine](docs/interface.png)

---

## What it actually does

This is not a generative model. Nothing is invented. The engine takes **your own
photograph** and transforms it, so everything it produces is original work derived
from an image you own.

The pipeline is deterministic: the same input, the same seed and the same settings
always produce the same frame, down to the pixel. That matters because it lets the
tool render a preview frame and an export frame from the same code path at different
resolutions, and it means a look you find once is a look you can reproduce.

### Flash core

The signature of on-camera flash is the inverse-square falloff: light drops off with
the square of distance, so whatever is near the lens blows out and everything behind
it collapses into black. A photograph carries no depth data, so the engine estimates
it — luminance combined with radial distance from the flash origin gives a usable
proxy for *near*. Bright means close. That estimate drives the falloff, the halation
bloom on the near subject, and the crush on everything behind it.

### Lens and grain

**Fisheye.** A conventional fisheye is a single function of radius: it bends every
direction equally. This one adds a term that peaks on the diagonals and vanishes on
the axes, `sin²(2θ)`, so the four corners curl toward the centre while the edge
midpoints stay comparatively straight. Warp strength is tied directly to centre
magnification, which means increasing the corner curl changes the *character* of the
bend without cropping the frame. Per-channel sampling offsets reproduce the colour
fringing real wide-angle glass shows at the edges.

**Stipple.** The speckled, photocopied texture is not a grain overlay. Noise is added
to luminance **before** the contrast curve, not after. Because of that ordering the
speckle concentrates in the midtones and clears out of the blacks and highlights,
which is what separates a stipple from television static. Three octaves of noise
give it clumping.

### The six movements

| Bank | Movement | Treatment |
|:--|:--|:--|
| 01 | **Effortless Cool** | Split-tone, bloom, fine grain, gate weave — the night-paparazzi look |
| 02 | **Tech Noir** | Green phosphor LUT, scanlines, horizontal sync displacement |
| 03 | **Analog Horror** | Tape warp, tracking bar, dropout bars, heavy grain |
| 04 | **Military Realism** | Ironbow FLIR ramp, targeting reticle, telemetry HUD, sweep line |
| 05 | **Glitch Art** | Slice displacement, block corruption, RGB channel separation |
| 06 | **Brutalism Digital** | Bayer ordered dither to 1-bit, hard modular grid, concrete typography |

### The noise family

Three banks turn the photograph into a grainy light gradient, black through violet to white.
Grain goes in before the contrast curve, so it gathers in the midtones. They skip the lens,
the neon edges and the tracking boxes. Of the flash core only *crush* applies, and a subject in
front of a bright wall is inverted so that the subject, not the wall, is what glows.

| Movement | Treatment |
|:--|:--|
| **Soft Bloom** | The frame melts into one soft body of light |
| **Eclipse** | The subject goes black, its edge burns and spreads outward in rings |
| **Fluted Glass** | The subject splits into vertical tubes of light, as if behind reeded glass |

Each bank caches its static per-pixel work and only recomputes the moving parts per
frame, which is what keeps playback interactive.

### LAB

The `LAB` button in the top bar opens a separate design studio. It does not touch the banks or
the presets. You start from an empty frame of any size and place camera symbols, print elements,
crosshairs, tracking boxes and vehicles on it, over your photo, over the current filter frame,
or over a drawn background.

| View | What it is for |
|:--|:--|
| **Deck** | Six finished layouts at a time. Keep what you like, shuffle the rest |
| **Rack** | Every layer as a channel: on/off, knob, level, solo, and its full settings below |
| **Shelf** | Symbol library on the left, settings on the right |
| **Map** | Eleven fixed places on the frame; pick a place, pick a symbol |
| **MFD** | The frame inside a cockpit bezel; each key cycles what sits next to it |

Symbols added from the Shelf or the Map come out as prints instead of flat colour. There are nine finishes:
Phosphor, Neon tube, Film halo, Reflective, Misregister, Riso, Cracked, Photocopy and Stencil. `Mixed` gives each
tile a different one, and a symbol lands on the frame with the finish its tile shows. Finish and strength can be
changed per symbol under `Print finish`; `Flat` turns it off. Designs made before this stay as they were.

Jets, helicopters and race cars are built in code from a build number, as a wireframe or as a
three-view drawing. Output goes up to 24 million pixels (4000 x 6000) as PNG, JPG or WebP, or as
symbols only on a transparent ground.

Keys: `1`-`5` views, `Space` shuffle, `Ctrl+Z` / `Ctrl+Y`, arrows nudge, `Delete`, `Ctrl+D`, wheel resizes,
`Shift`+drag turns the selected vehicle, `Alt`+drag skips snapping, `Esc` goes back.

Typefaces, cut down to the letters needed, all under the SIL Open Font License 1.1: Departure Mono,
Geist Pixel, Geist Mono, Workbench, Doto, Mona Sans, Anybody, Instrument Serif, Michroma. The `Kenney`
crosshairs are redrawn from the Kenney Crosshair Pack (CC0). The `Signs` are paths generated with
milsymbol (MIT, Måns Beckman).

### Tracking

Objects are detected once per input with TensorFlow.js COCO-SSD, or with a built-in
luminance-blob detector when no model is available — a fallback that suits the
aesthetic, since under flash *bright* already means *near* means *subject*. Detected
regions get HUD corner brackets and an ID badge anchored to the primary box. Box
geometry is mapped through both the frame fit and the fisheye warp, so brackets stay
locked to their subject rather than floating over it.

---

## Running it

Open `nyta_creative_engine.html` in Chrome. That is the whole installation.

For a windowed app without tabs or an address bar, run `install_shortcut.ps1` once:

```powershell
powershell -ExecutionPolicy Bypass -File install_shortcut.ps1
```

It creates a desktop shortcut that launches Chrome in application mode against its own
profile, and points that profile's downloads at an `OUTPUT` folder next to the tool, so
exports land beside the project instead of in Downloads. `NYTA.bat` does the same thing
and resolves its own location, so it keeps working if you move the folder.

The interface font is embedded in the file as base64, so the tool renders identically
with no network connection. Only COCO-SSD needs the internet; without it the engine
falls back to blob detection and says so.

On a phone, open `mobile.html`: pick a photo and it renders all thirteen looks with fixed settings,
to download one by one or together.

### Working with it

Drop a flash-lit frame into the left panel. Tune the flash core until the background
sits where you want it — *background floor* is the control that decides how much of
the scene behind the subject survives. Toggle banks on and off; a disabled bank drops
out of the sequence and the video shortens. Click a segment on the timeline to jump to
the middle of that movement, which is the fastest way to judge a look.

`RECORD WEBM` captures the sequence. `STILLS` renders each movement's midpoint at up to
3× the output size, and the numbered buttons below it download any one of them on its
own. `GRAB FRAME` saves whatever is on screen. Playback speed (1× to 16×)
applies to both preview and recording.

Ctrl+Z and Ctrl+Y walk the undo stack — one entry per slider gesture, not per pixel of
travel. Five preset slots hold a complete configuration each and survive restarts;
export them to JSON for a backup that outlives the browser profile.

---

## Built with

Vanilla JavaScript and the Canvas 2D API. TensorFlow.js and COCO-SSD for detection.
Chakra Petch for typography. No framework, no bundler, no dependencies to install.

## License

MIT — see [LICENSE](LICENSE).
