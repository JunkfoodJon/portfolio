# Portfolio — Eight Faces

A 3D portfolio built with **Three.js**: eight projects on the eight faces of one glowing white crystal in a black void. There is no HTML interface — the crystal and the information on its faces *are* the interface. No build step, no network: pure ES modules and a vendored copy of three.

## How it behaves

- **Drag** to spin the crystal. Let go mid-motion and it coasts freely, then settles back into a slow idle turn. Dragging down always moves the front down, at any angle.
- **Scroll (or pinch) to approach.** One continuous depth value drives everything: the face under the cursor turns to the camera as you come in (until a face is framed, scrolling over another face turns to that one instead), the glow drains out of the glass and the panel resolves. Scroll the other way and it reverses exactly; nothing snaps.
- **Keep scrolling to go inside the face.** Each project is an engraved picture that never ends: a detail of each plate (a portal) is the next plate, and the last leads back to the first. Scrolling leans toward the cursor while the path carries you on to the next portal, which always stays on screen; dragging pans.
- **Go deeper and colour arrives.** The surface is white light; each plate further down takes on more of that project's palette, full by the end of the first loop, and every loop after swaps the palette round so the zoom never repeats exactly. Motes drift in the dark of the deeper plates, and past the first loop they join into constellations.
- **Click** a face to approach it, click it again to fly to the next plate, and click empty space to come back out one plate at a time. Clicking or tapping words too small to read flies to them instead, sized to the screen.
- **Pinch** inside a plate follows the fingers one for one, about the point between them. On a portrait screen, long lines wrap.
- **Esc / Backspace** is the easy way out: one smooth reverse zoom, however deep you are, back to the whole face (a second press leaves it). It leaves briskly and glides in; the deeper you were, the longer it takes (up to about six seconds).
- **Words arrive as you reach them.** Once a plate's text is big enough to read it sets itself in the world's own way (typed behind a caret, decoded out of glyphs, or risen line by line), figures count up to their values, and the words take on the world's colours with depth. Every text sits on a soft dark plaque so it reads against the engraving.
- **Words take shape as you scroll in.** Each world plays its own effect on its words, driven by how far you have scrolled into the plate (never by a clock), so scrolling back plays it in reverse; every effect ends as plain readable text. Isoline's text pulls up out of a liquid pool with contour rings and figures standing up as blocks; Arachnia's gathers as dew beads on silk behind a spider caret; Rubix's letters are tiles that flip and lock, figures in turning cogs; ThoughtSlayer's are thoughts being read (ghosts converging under a focus ring, locking with a verdict colour, figures guessing before they settle); Choir's are stained glass lit from behind; ShadowMan's step out of their shadows and bend through the eye's lens; Lightify's are pressed into turning vinyl and glow with the music; DoppelStream's arrive as blocky compression sharpening one hop at a time.
- **The sides run into one another.** Past a side's last chapter, the last portal opens on the next side's first plate, which washes out from it until it is the whole screen; scrolling back closes it again. Keep scrolling and you pass through all eight.
- **The crystal remembers.** A side you have been into keeps its colour in the glass and along its edges, the more the further in you went; see all eight and the crystal is a spectrum. Kept in the browser's local storage, nowhere else.
- **A tick on arrival:** on phones that can vibrate from a page, each plate reached gives a small one.
- **Each side has its own address** (`…/#lightify`): opening it flies straight to that side, and the address bar follows the side being looked at.
- **Some sides end in a link** to their public page, set on the last plate of the last chapter, just before the words come round again; a tap opens it in a new tab.
- **Each face has its own music.** Silent at the crystal; it fades in as a face turns to you and reaches full volume by the second plate, never louder. Deeper, the arrangement fills out instead. Sound starts after the first click or key press (browsers don't count a scroll); **M** mutes.
- Keys: **1–8** jump to a project, **← →** spin / previous–next project, **↑ ↓** approach / retreat, **Enter** approaches, **Esc / Backspace** rewind to the whole face, then leave it, **M** sound on / off.

## Project Structure

```
Portfolio/
├── index.html              # Entry point + importmap (three → ./vendor)
├── css/void.css            # Black ground, a hover label, a hint (+ plain-page fallback)
├── vendor/three/           # three.module.js r165 (vendored — runs offline)
└── js/
    ├── content.js          # ← Edit this: project text, figures, status
    ├── main.js             # Boot, WebGL-failure fallback, frame loop, frame-time governor
    ├── crystal.js          # The scene: crystal, face shaders, borders, picking, framing
    ├── pilot.js            # Camera, input, flick physics, the depth value, wall navigation
    ├── wall.js             # The zoomable information picture drawn onto a face (Canvas 2D)
    ├── emblems.js          # The 8 animated emblems → textures, FaceRenderer
    ├── worlds/             # Faces that are paintings you fall into (endless zoom)
    │   ├── world.js        #   plate chain, zoom path + loop, inscriptions, PlateRenderer
    │   ├── sdf.js          #   GLSL distance primitives + the isoline-engraving line work
    │   ├── arachnia.js     #   Arachnia: Web → Dewdrop → Thread → Mind → Web
    │   ├── rubix.js        #   OpenRubixMachina: Box → Machine → Glyphs → Box
    │   ├── thoughtslayer.js #  ThoughtSlayer: Mind → Eye → Thought-stream → Verdict → Mind
    │   ├── choir.js        #   Choir of Souls: Window → Rose → the Choir → the Field → Window
    │   ├── shadowman.js    #   OpenShadowMan: Desktop → the Eye (its reflection) → Desktop
    │   ├── lightify.js     #   Lightify: Record → Groove → Range → Light → Record
    │   ├── doppel.js       #   DoppelStream: Desk → Streamer's screen → Viewer's screen → the Wire → Desk
    │   └── isoline.js      #   Isoline: Studio → Form → Slice → Proof → Studio
    ├── audio.js            # Each world's music: depth → volume, generative scores (or a `track` file)
    ├── post.js             # HDR target → bloom chain → composite
    └── dossier.js          # Plain readable page, used only when WebGL is unavailable
```

## Configuring Your Projects

Edit `js/content.js`. Order is face order (0–7); faces `i` and `i+1` share an edge:

```js
{
  id: 'arachnia',
  name: 'Arachnia',
  tagline: 'One line.',
  kind: 'Desktop AI workbench',
  status: 'In active development',
  version: 'v0.2.6',
  platform: 'Windows · Rust',
  summary: '…',                              // Overview → "In short"
  highlights: ['…'],                         // Overview → one disc each
  inside: [{ title: '…', text: '…' }],       // Inside → one disc each
  stack: [['Language', ['Rust 2024']]],      // Stack → one disc per group
  stats: [{ value: 403, suffix: 'K', label: 'lines of Rust' }],   // Numbers
}
```

The crystal is white light until a side has been explored; `tint` is the colour it then takes on (and the plain page's hue). A side with a public page has `link: { url, text }` (its world's `linkAt` places it); private addresses never go in. `SITE.contact` shows a contact line on the plain page.

`node figures.mjs` (kept out of the published site) recounts versions, lines and tests from the project folders beside this one; `--write` puts them into `content.js`.

To change what a face *looks like*, edit its builder in `js/emblems.js` (`BUILDERS`, same order). Colours there are folded to brightness.

A face can instead be a **world** (`js/worlds/`): a chain of engraved plates, each with a portal that the next plate fills, the last leading back to the first, so scrolling never ends. Its words come from the same `content.js` entry, set into the plates as inscriptions. Every face now has one; a new project's world is registered in `WORLDS` in `world.js`. Portals are circles `[x, y, r]` or rectangles `[x, y, r, aspect]` (a screen inside a screen), and an inscription's text may be a function of how many plates deep it is. A world's optional `textFx` (GLSL) reshapes its words: when the words' canvas redraws, `PlateRenderer` turns it into a distance field (a jump flood), and the effect reads it through `words(uv)` (distance to the nearest letter, that letter's scroll progress, accent mark and size); `js/worlds/sdf.js` holds the shared shape helpers.

## Testing the fallback

`http://localhost:8080/?flat` forces the plain readable page (also used automatically if WebGL cannot start).

## Running Locally

You need a local HTTP server (browsers block ES module loading from `file://`).

**Option A — Python (recommended, zero install):**
```bash
python -m http.server 8080
# then open http://localhost:8080
```

**Option B — Node.js:**
```bash
npx serve .
# or
npx http-server . -p 8080
```

**Option C — VS Code Live Server extension:**  
Right-click `index.html` → "Open with Live Server"

## Browser Support

Any modern browser with WebGL2. Chrome, Edge, Firefox, Safari 15+.

## Notes

- There are no video or image assets: every emblem is generated at runtime as line geometry and rendered to a 1024² multisampled texture. Only faces turned toward the camera are redrawn.
- Three.js is vendored (`vendor/three/three.module.js`, r165) — no CDN, works offline. Bloom and tone mapping are implemented in `js/post.js` with core three only.
- Animation uses real elapsed time, so a slow GPU gets fewer frames rather than slow motion. The site always runs in full motion; it does not follow `prefers-reduced-motion`.
- **Quality tiers.** By default the scene is drawn at pixel ratio 2 whatever the screen: a 1080p screen is supersampled (3840×2160, scaled down by the browser), a 2× screen is drawn natively. The HDR target has no MSAA and no depth buffer: the crystal's border lines are thin quads that antialias themselves (1.2 px wide below ratio 1.5, matching the multisampled lines they replaced), and the crystal is convex, so back edges are hidden by which way their faces point and the focused face is simply drawn last. Plates (`PlateRenderer`) are sized to the drawing buffer up to 3072² (`?ultra` allows 4096²), while their line work stays sized to the screen's own pixel, so every tier shows the same engraving, drawn more or less finely. Glow and the crystal's border lines are also sized in screen pixels, so they look the same at every ratio. Emblems stay at 1024² with 4× MSAA (at 2048² their 1-pixel lines would come out half as bright), drawn through one shared multisampled buffer and resolved into each emblem's own plain texture, and the words' canvas at 2048² with a 1024² distance field.
- **Plates drawn on the screen.** Close to a face (from about its window inward), wherever the square plate target would show at no more than about a texel per pixel and the drawing buffer is no larger, the plate shader is run straight into the screen's pixels through the face's own perspective (`Crystal.faceScreenMap`) and the face reads it a pixel for a pixel: no resampling, no mipmaps, and on a phone about a third of the pixels. Phones spend that on their screen's own density up to 2 (1.5 before; 1 where Android reports ≤ 4 GB).
- **At rest.** Untouched and unmoved, only a plate's slow drift changes, so it is drawn every other frame while the crystal keeps its own rate. The wash's still noise is baked once into a 1024² texture.
- **Words while zooming.** While the view moves, the words' canvas is drawn at the nearest eighth of an octave of the zoom and the plate shader reads it that much in (`World.drawScale`, `uWf`): the letters keep sizes the browser has already rasterised, which cuts the CPU cost of a zooming frame two to four times. At rest it is drawn exactly, so a still view is unchanged to the pixel.
- **120 Hz screens** are drawn every other frame (60 fps) while nothing is touched or flown; any input, fly, coast or rewind gets every frame again.
- **Governor** (`main.js`): one way only, so it never oscillates. After about 1.5 s under ~45 fps (counted in time, a frame counting for at most 50 ms so a one-off hitch does not trip it) it lowers the pixel ratio 2 → 1.5 → 1; after that, under ~26 fps, it shrinks the plates to 0.7. Frames spent redrawing the words' canvas (CPU work that fewer pixels would not speed up) are not counted.
- If a stale page loads after an edit, hard-reload: `python -m http.server` sends no cache headers and browsers cache modules heuristically.
