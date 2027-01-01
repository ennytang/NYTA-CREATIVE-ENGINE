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
the presets. It always starts with an empty sheet and four choices:

| Choice | What happens to your photo |
|:--|:--|
| **Background** | The person or object in front is removed, the hole is filled from the scene around it, and the result becomes the background of the sheet |
| **Character** | The person is cut out, hair included, and lands on the sheet as a piece you can move, scale and turn |
| **Photo** | Any photo goes on the sheet as it is; nothing is cut, removed or downloaded |
| **White page** | No photo: a blank white sheet, with text and symbols turning dark on it |

Background and Character can use the same photo, so text and symbols fit between a person and the place behind them.
If the result needs a hand, a brush erases or brings back parts of the cutout, and another brush
removes leftovers from the background.

Everything else is added step by step from the bar on the left. A category opens when pressed and
closes when pressed again.

| Category | What it holds |
|:--|:--|
| **Page** | Size, palette, dark or paper ground |
| **Photo** | Background, character, any photo as it is, and the photo or frame open in NYTA |
| **Vehicle** | Race car, jet, helicopter |
| **Text** | Words, typeface, text blocks |
| **Symbols** | Camera symbols, graphics, crosshairs, signs, stickers (flying wings, patches, tapes, plates), and their print finish |
| **Targets** | Crosshair (full sheet: 12 line layouts, or centre only: 24 shapes from a small plus up, with size and weight) and tracking boxes |
| **Finish** | Glow, colour shift, grain, screen photo |
| **Layers** | Everything on the sheet: hide, delete, open its settings |
| **Templates** | Six finished layouts around your photo, your saved styles, recent sheets |

Hold `Ctrl` to select several pieces: click them, or drag a box around them. Colour, typeface, finish, scale,
angle, opacity and alignment then change on all of them at once. `Ctrl+A` selects everything.

Photos are processed on your own computer and are never uploaded. The two models live in the `lab`
folder, which has to stay next to `nyta_creative_engine.html` (79 MB). Without it the rest of LAB
works, only Background and Character do not. They run on the graphics card through WebGPU and fall back
to the processor, which is slower. `NYTA.bat` and the shortcut ask Chrome for the faster card on
computers that have two.

Symbols come out as prints instead of flat colour. There are nine finishes:
Phosphor, Neon tube, Film halo, Reflective, Misregister, Riso, Cracked, Photocopy and Stencil. `Mixed` gives each
tile a different one, and a symbol lands on the sheet with the finish its tile shows. Finish and strength can be
changed per piece under `Print finish`, on a character too; `Flat` turns it off.

Jets, helicopters and race cars are built in code from a build number, as a wireframe or as a
three-view drawing. Output goes up to 24 million pixels (4000 x 6000) as PNG, JPG or WebP, or as
everything you added on a transparent background.

Keys: `1`-`9` categories, `Space` shuffles while Templates is open, `Ctrl+Z` / `Ctrl+Y`, arrows nudge, `Delete`,
`Ctrl+D`, wheel resizes, `Shift`+drag turns the selected vehicle, `Alt`+drag skips snapping, `Esc` closes.

Typefaces, cut down to the letters needed, all under the SIL Open Font License 1.1: Geist Pixel,
Geist Mono, Mona Sans, Anybody, Michroma, Special Gothic, Gloock, Bodoni Moda, Playfair, Stack Sans
Notch, Unbounded, Host Grotesk. The `Kenney`
crosshairs are redrawn from the Kenney Crosshair Pack (CC0). The `Signs` are paths generated with
milsymbol (MIT, Måns Beckman). The cutout uses U²-Net (Apache 2.0, Xuebin Qin and others), the background
fill uses LaMa (Apache 2.0, Roman Suvorov and others), both compressed to 8 bit and run with TensorFlow.js (Apache 2.0). The licence text is in `lab/LICENSE.txt`.

### Tracking

Objects are detected once per input with TensorFlow.js COCO-SSD, or with a built-in
luminance-blob detector when no model is available — a fallback that suits the
aesthetic, since under flash *bright* already means *near* means *subject*. Detected
regions get HUD corner brackets and an ID badge anchored to the primary box. Box
geometry is mapped through both the frame fit and the fisheye warp, so brackets stay
locked to their subject rather than floating over it.

---

## Running it

Open `nyta_creative_engine.html` in Chrome, with the `lab` folder next to it. That is the whole installation.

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

On a phone the site opens `mobile.html`: pick a photo and it renders all thirteen looks with fixed
settings, to download one by one or together. The `LAB` button there opens `mobile_lab.html`, the same
LAB without the filter engine:

- Categories sit at the bottom and open as a sheet you can drag taller or shut.
- Tap a piece to select it, tap again for its settings. Two fingers scale, turn and move it, or zoom the
  background photo. While a brush is open, two fingers zoom in.
- The photo tools ask before their first download: 33 MB for **Character**, 79 MB when **Background** is
  used too. They are kept in the browser after that.
- Very large sizes are saved at up to 12 million pixels.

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
