# Fruit Ninja

A browser-based fruit-slicing arcade game built with vanilla JavaScript and SVG (via a bundled Raphael.js), wrapped in a custom "Dark Dojo" visual skin. Drag your blade across flying fruit to score points, dodge bombs, and survive as the pace ramps up — all client-side, no build step, no server required.

## Quick Start

Open `index.html` directly in a browser, or — for the most consistent cross-browser audio behavior — serve the folder with any static file server:

```bash
cd fruit-ninja
python3 -m http.server 8000
# then visit http://localhost:8000/index.html
```

The title font (Cinzel Decorative + Rajdhani) loads from Google Fonts, so an internet connection is needed for the styled look; offline, it falls back to Georgia/Times.

## How to Play

Click-and-drag (or touch-and-drag on mobile) across the play field to swing a blade through anything in its path. Five fruit types are worth points when sliced; a bomb ends your combo and your fruit if you hit it. Missing three fruit — letting them fall off the bottom of the screen uncut — ends the round.

The home screen doubles as a menu *made of fruit*: slicing the peach opens the Dojo, slicing the watermelon starts a New Game, and slicing the bomb opens Quit.

## Game Mechanics

These are the actual rules as implemented in `scripts/all.js`, not approximations:

- Fruit spawn in "volleys." The game starts allowing 2 fruit in the air at once; every time your score passes `volleyNum × volleyMultipleNumber` (starting at 2 × 5 = 10), the volley size increases by one and the multiplier grows by 50 — so the simultaneous fruit count climbs quickly as you score.
- Each spawned object has a 1-in-8 chance of being a bomb; otherwise it's a random pick from the five fruit types.
- Slicing any fruit splits it into two rotating half-sprites with a color-matched juice splatter; slicing a bomb instead pauses all fruit, shakes the background, and plays a white explosion flash that ends the round.
- Three missed fruit (fallen off-screen uncut) trigger Game Over via an `X` / `XX` / `XXX` indicator that fills in above the play field.
- The "BEST" label shown next to the live score is a **static placeholder** reading `BEST 999` — there's no actual high-score tracking, `localStorage`, or cookie use anywhere in the bundle. It never updates.
- The Dojo and Quit menu options are **unfinished placeholders** inherited from the original demo: slicing either just flashes a "Coming Soon" banner for two seconds before returning to the main menu.

## Project Structure

```
fruit-ninja/
├── index.html            decorative shell + the original game's DOM hooks (#extra, #view)
├── images/
│   ├── index.css         "Dark Dojo" UI theme (281 lines)
│   ├── fruit/             18 sprites: 5 fruit types × (whole + 2 sliced halves) + bomb
│   └── *.png / *.jpg / *.gif   menu icons, HUD elements, miss indicators, backgrounds
├── scripts/
│   └── all.js             the entire game engine, pre-bundled into one file (5,032 lines / 38 modules)
└── sound/
    └── *.mp3 / *.ogg       6 effects, each shipped in both formats for cross-browser fallback
```

## Architecture

### A single pre-bundled file

The whole engine ships as one compiled file, `scripts/all.js`. A header comment dates it to 2012 and credits an internal tool called `jsbuild 0.9.6`. The first ~20 lines implement a tiny AMD-style loader (`define()` / `require()`), and everything else in the file is 38 separate "modules" registered by string path (e.g. `scripts/object/knife.js`) even though they all live in one physical file. The real entry point is the very last line: `startModule("scripts/main")`.

### Rendering is SVG, not canvas

`index.html` declares a `<canvas id="view">` sized 640×480, but the code never calls `getContext` on it anywhere — that canvas is just a transparent, cursor-styled placeholder layered on top of the real graphics. Actual rendering happens through `scripts/layer.js`, which creates one Raphael.js "paper" (an SVG surface) per logical layer — `default`, `light`, `knife`, `fruit`, `juice`, `flash`, `mask` — each an absolutely-positioned `<div class="layer">` stacked by z-index inside `#extra`. Every fruit, juice splash, blade slash, and menu icon is a live SVG element being manipulated, not a bitmap drawn to canvas.

### Custom timeline and easing

`scripts/timeline.js` and `scripts/lib/tween.js` implement a small task scheduler with named easing curves (linear, quadratic, exponential, circular, back) that everything — fruit trajectories, fades, menu transitions — schedules into, instead of calling `setTimeout`/`requestAnimationFrame` directly throughout the codebase.

### Messaging and state

`scripts/message.js` is a minimal publish/subscribe bus (`postMessage` / `addEventListener`) decoupling input from physics from UI. `scripts/state.js` exposes named state slots (`game-state`, `sence-name`, `sence-state`) with `.is()` / `.set()` / `.hook()` helpers, acting as a lightweight state machine for what scene is active and whether a round is playing or over.

### Input handling

`scripts/control.js` wires a custom `Ucren.BasicDrag` helper from the bundled `scripts/lib/ucren.js` micro-framework. It checks `"ontouchstart" in window` at runtime to transparently bind touch or mouse events, so slicing works the same way whether the visitor has a mouse or a finger.

## Module Map

**Core engine** (`scripts/*.js`)

| Module | Responsibility |
|---|---|
| `collide.js` | Line–ellipse intersection math testing each blade stroke against fruit hit-circles |
| `control.js` | Drag/click capture and canvas position tracking |
| `game.js` | Round lifecycle: spawning, scoring, difficulty ramp, bomb and miss handling |
| `layer.js` | SVG layer/z-index manager wrapping Raphael |
| `main.js` | Entry point; routes slice events to either the menu or the active round |
| `message.js` | Publish/subscribe event bus |
| `sence.js` | Scene manager (home-menu, game-body, dojo-body, quit-body) and their transitions |
| `state.js` | Named state slots with a small state-machine API |
| `timeline.js` | Animation task scheduler — the engine's clock |
| `tools.js` | Angle/radian and small geometry helpers |

**Bundled third-party libraries** (`scripts/lib/*.js`)

| Module | Responsibility |
|---|---|
| `buzz.js` | HTML5 audio library handling mp3/ogg fallback playback |
| `raphael.js` | Raphael.js 1.5.2 — the SVG/VML vector graphics library actually doing the drawing |
| `sound.js` | Thin wrapper exposing `create()` / `play()` / `stop()` over buzz.js |
| `tween.js` | Easing functions driving the timeline |
| `ucren.js` | The author's own micro-framework: DOM helpers, browser sniffing, a `Class()` helper, the `BasicDrag` mouse/touch abstraction, and the event dispatcher behind `message.js` |

**Factories** (`scripts/factory/*.js`)

| Module | Responsibility |
|---|---|
| `displacement.js` | Generic positional/motion model for simple decorative objects |
| `fruit.js` | The fruit class: creation, types, throw physics, slicing, falling, rotation |
| `juice.js` | Juice-splatter particles spawned on a successful slice |
| `rotate.js` | Looping/oscillating rotation helper (e.g. the dojo icon) |

**Scene & UI objects** (`scripts/object/*.js`)

| Module | Responsibility |
|---|---|
| `background.js` | Background art plus the screen "wobble" triggered by a bomb hit |
| `console.js` | Tiny on-screen log used during the loading splash |
| `developing.js` | "Coming Soon" banner for the Dojo/Quit placeholders |
| `dojo.js` | Rotating dojo/torii icon on the home menu |
| `flame.js` | Flickering flame trail attached to a bomb while it's in flight |
| `flash.js` | White flash/spark at the exact point a fruit is sliced |
| `fps.js` | FPS counter (wired up but disabled in `sence.js`) |
| `game-over.js` | Game Over screen shown after the third miss |
| `home-desc.js` | Descriptive subtitle text on the home screen |
| `home-mask.js` | Dimming mask behind the home menu |
| `knife.js` | The blade trail: tracks drag points, draws fading SVG strokes, reports segments for collision testing |
| `light.js` | The white explosion sequence triggered by slicing a bomb, leading into Game Over |
| `logo.js` | Home screen logo graphic |
| `lose.js` | The 3-strike miss tracker (`X` / `XX` / `XXX`) and its floating popup |
| `new-game.js` | "New Game" button icon (watermelon-themed) |
| `new.js` | Small "New" badge on the home menu |
| `ninja.js` | Ninja character illustration on the home screen |
| `quit.js` | "Quit" button icon (bomb-themed) |
| `score.js` | Live score display and the non-functional "BEST" label |

## Fruit Reference

Each fruit's image set, hit radius, and juice color are defined as data in `factory/fruit.js`:

| Type | Size (px) | Hit radius | Juice color |
|---|---|---|---|
| Peach | 62 × 59 | 37 | `#e6c731` (gold) |
| Watermelon (`sandia`) | 98 × 85 | 38 | `#c00` (red) |
| Apple | 66 × 66 | 31 | `#c8e925` (green) |
| Banana | 126 × 50 | 43 | none (no splatter) |
| `basaha` | 68 × 72 | 32 | `#c00` (red) |
| Bomb (`boom`) | 66 × 68 | 26 | n/a — triggers explosion instead |

Each non-bomb type ships three sprites: the whole fruit plus two pre-rotated half pieces (`-1.png` / `-2.png`) swapped in on a successful slice.

## Assets

- **Images** — 40 files total: the 16 fruit sprites above, plus UI chrome (logo, ninja, dojo icon, menu buttons, the `x`/`xx`/`xxx` miss indicators in both normal and "flash" variants, background, shadow, smoke, and flash overlays).
- **Sound** — 6 effects (`menu`, `start`, `throw`, `splatter`, `boom`, `over`), each shipped as both `.mp3` and `.ogg` — a typical 2012-era pairing so the right format is available regardless of browser.

## Visual Theme

`images/index.css` (281 lines) layers a "Dark Dojo" skin around the original engine: a radial red/purple vignette, ten independently-timed rising ember particles, Cinzel Decorative + Rajdhani Google Fonts for the glowing FRUIT / NINJA title, a corner-bracketed decorative stage frame, and a subtle CRT scanline overlay. All of it is positioned so the original gameplay element IDs (`#extra`, `#view`, etc.) and their JavaScript wiring are untouched.

Source-code comments are mixed-language: the original 2012 game logic is commented in Chinese (collision math, module headers), while the redesigned CSS and HTML markup use English throughout.

## Known Limitations

- Dojo and Quit are placeholders, not real features (see above).
- No score persistence: "BEST 999" never changes.
- The bundle retains legacy IE6/VML and old-Safari compatibility branches inside `ucren.js` and the embedded Raphael.js — vestigial for any current browser, but left intact since this is a single compiled file rather than a buildable source tree.
- No `package.json` or build tooling is included; `scripts/all.js` is the final artifact, not a source file meant to be edited module-by-module without care (editing it means editing the bundle directly).

## Credits

- Original game engine: **dron**, [ucren.com](http://ucren.com) (2012), compiled via an internal tool labeled `jsbuild 0.9.6`.
- Bundled libraries: **Raphael.js 1.5.2** by Dmitry Baranovskiy (MIT license, per its embedded header) for SVG/VML rendering, and **buzz.js** for HTML5 audio playback.
- "Dark Dojo" UI redesign (header/footer markup, particle/vignette/scanline effects, typography): added on top of the original engine without modifying its gameplay logic or element IDs.
- No `LICENSE` file is included in this archive; check the original sources above before redistributing.

## Project Stats

| File | Lines |
|---|---|
| `index.html` | 60 |
| `images/index.css` | 281 |
| `scripts/all.js` | 5,032 (38 bundled modules) |
| **Total** | **5,373** |

40 image assets, 12 audio files (6 effects × 2 formats), ≈1.4 MB uncompressed package size.
