# 30-Day Assignment — Project Documentation

**Student:** Bailey Wheeler\
**Course:** Interactive Design Concepts, Ricky Yurewitch\
**Period covered:** October 17 – November 27, 2026\
**Home page (every project, playable):** <https://billyl0uis.github.io/30dayassignment/>\
**Specimen wall (all 30 days on one page):** <https://billyl0uis.github.io/30dayassignment/specimen-wall/>\
**Source code:** https://github.com/billyl0uis/30dayassignment

---

## Overview

The 30-day assignment was to make one project a day. This document covers all 30 days, numbered to match my process slides; day 30 is the specimen wall that lays the whole month out on one page. One more project made alongside the daily work, Gaffer Glass, is at the end.

Most of them are browser-based tools and games about making things by hand: glassblowing, silversmithing, metal fold-forming, natural-history specimen prep and painting. The idea running through the set is to model a real craft process closely enough that the software teaches cause and effect (heat, gravity, volume, balance, chemistry) before you try it at the bench, and, in the later projects, to produce printable plans you can actually take into a hot shop. A few days were hands-on or other work instead: pulling cane, 3D printing, preparing a scan for printing, and AI video tests.

The projects build on each other. The early ones (days 1–8) are single self-contained HTML files. Most of the software projects after that are larger Vite + React + three.js apps with test suites, and several share code: Flacon reuses Finial's vessel core, and Bits and Assembly reuse Jackline's profile and volume maths.

### Common technology

| Used in | What |
|---|---|
| Most projects | HTML, CSS and JavaScript in the browser; nothing is sent to a server |
| 3D projects | [three.js](https://threejs.org/), often through react-three-fiber |
| Most projects from day 9 on | Vite + React (some TypeScript), unit tests with Vitest or Node's test runner |
| Sound | Synthesised with the Web Audio API, no audio files |
| Saving | Each browser's `localStorage`, plus `.json` design files where noted |
| Hosting | GitHub Pages (built copies live in each project's `play/` folder) |

### How to run any project

- **Single-file projects** (Tuxedo Tail through Vitrigraph Lab, Pulled Pony, Glass Sketchbook): open `index.html` in a browser, or use the live link.
- **Vite projects:** in the project folder run `npm install`, then `npm run dev`, and open the localhost address it prints. `npm test` runs the tests.
- **Projects that load data files** (Paint Mixer, Hot Shop Atlas, Tab Shelf, Mass): run `python3 -m http.server` in the folder, because browsers block those files when opened straight from disk.

### Project index

| Day | Project | Kind | Link |
|---|---|---|---|
| 1 | Tuxedo Tail | 3D toy | [play](https://billyl0uis.github.io/30dayassignment/tuxedo-tail/) |
| 2 | InstaFace | Social app (accessibility) | [play](https://billyl0uis.github.io/30dayassignment/instaface/) |
| 3 | Silverbench | Silversmithing simulator | [play](https://billyl0uis.github.io/30dayassignment/silverbench/) |
| 4 | Foldline | Metal fold-forming simulator | [play](https://billyl0uis.github.io/30dayassignment/foldline/) |
| 5 | Goblet Works | 3D glassblowing sandbox | [play](https://billyl0uis.github.io/30dayassignment/goblet-works/) |
| 6 | Clean Bones | Osteology prep game | [play](https://billyl0uis.github.io/30dayassignment/clean-bones/) |
| 7 | Carcass | Specimen prep simulator | [play](https://billyl0uis.github.io/30dayassignment/carcass/) |
| 8 | Vitrigraph Lab | Glass cane learning game | [play](https://billyl0uis.github.io/30dayassignment/vitrigraph-lab/) |
| 9 | Glass Mash | 3D glass sketchbook | [play](https://billyl0uis.github.io/30dayassignment/glass-mash/play/) |
| 10 | Glass Blocks | 3D glass form builder | [play](https://billyl0uis.github.io/30dayassignment/glass-blocks/play/) |
| 11 | Glass CAD | Parametric CAD for glass | [play](https://billyl0uis.github.io/30dayassignment/glass-cad/play/) |
| 12 | Jackline | Vessel profile designer | [play](https://billyl0uis.github.io/30dayassignment/jackline/play/) |
| 13 | Glass Finder | Used equipment search | [open](https://claude.ai/artifact/Wo8QjNoi2NP9DwsyZznYQQ?sk=XlOZnQC4Rpv0byH5ArMCqg) |
| 14 | Finial + Flacon | Lidded jar and perfume bottle planners | [Finial](https://billyl0uis.github.io/30dayassignment/finial/play/) · [Flacon](https://billyl0uis.github.io/30dayassignment/flacon/play/) |
| 15 | Pulled Pony | Hot-glass sculpting toy | [play](https://billyl0uis.github.io/30dayassignment/pony/) |
| 16 | Paint Mixer | Paint colour-mixing app | [open](https://billyl0uis.github.io/30dayassignment/paint-mixer/) |
| 17 | Hot Shop Atlas | Map of US glass studios | [open](https://billyl0uis.github.io/30dayassignment/hot-shop-atlas/) |
| 18 | Armature | Metal + glass sculpture builder | [play](https://billyl0uis.github.io/30dayassignment/armature/play/) |
| 19 | Assembly | Multi-part glass sculpture planner | [play](https://billyl0uis.github.io/30dayassignment/assembly/play/) |
| 20 | Mass | Solid hot-glass sculpting | [play](https://billyl0uis.github.io/30dayassignment/mass/) |
| 21 | Bits | Hot-applied decoration planner | [play](https://billyl0uis.github.io/30dayassignment/bits/play/) |
| 22 | Cricket's Skull | 3D-printable skull from a scan | images in section |
| 23 | Pulled Plain Cane | Hot glass at the furnace | photo in section |
| 24 | Claude Connectors Request | Tool access | — |
| 25 | Glass Sketchbook | 3D planner for blown glass | [play](https://billyl0uis.github.io/glass-sketchbook/) |
| 26 | French Curves | 3D-printed drafting tools | — |
| 27 | Scholarship Application | Application | — |
| 28 | Tab Shelf | Chrome tab saver + extension | [open](https://billyl0uis.github.io/30dayassignment/tab-shelf/) |
| 29 | Cat video tests | AI video (Higgsfield) | [watch](https://drive.google.com/drive/folders/1PAls5mAbVUUzq2ZGoyNYmyooQQN7RP7G?usp=drive_link) |
| 30 | Specimen Wall | Project display (Paper + web page) | [open](https://billyl0uis.github.io/30dayassignment/specimen-wall/) |
| + | Gaffer Glass | Glassblowing business game | run locally (`npm run dev`) |

---

## Day 1 — Tuxedo Tail

**Live:** https://billyl0uis.github.io/30dayassignment/tuxedo-tail/ · **Folder:** `tuxedo-tail/` · **Stack:** one HTML file, three.js r128

**What it is.** A 3D browser toy. You stroke a tuxedo cat with a hand cursor from its head, along its back, to the tip of its tail, and every finished stroke makes the tail a little longer. Keep going and the tail outgrows a ruler, a baguette, the cat, a car, a city bus and a blue whale, up to an Olympic pool.

**How to use.** Move the hand over the head and along the back to the tail tip (drag, hover, or drag a finger). Stroking against the fur or slipping off restarts the stroke. Click once to turn on sound.

**How it works.**
- The cat is one smooth mesh built at load time from a signed-distance-field description of its parts; the head and ears move on a small skeleton.
- The tail is a chain of rings along a path that arcs up, drops to the floor and winds away as it grows. It moves in cat body language: a lazy swish, a quivering raised tip while petted, a lash when stroked the wrong way.
- Purring and meowing are synthesised with Web Audio. Progress is saved in `localStorage`.

---

## Day 2 — InstaFace

**Live:** https://billyl0uis.github.io/30dayassignment/instaface/ · **Folder:** `instaface/` · **Stack:** one HTML file, no libraries

**What it is.** A practice social feed for older people: Instagram-style stories and photos combined with a Facebook-style timeline, with big text and big buttons. Liking, double-tapping, commenting, stories, notifications and a profile all work, but nothing ever leaves the device, so it is a safe place to learn how social media works.

**How to use.** Type your name, scroll the feed, tap a story, like and comment. Write a post or add a photo and tap **Share post**, then watch the Alerts tab. The **A A A** buttons change the text size.

**How it works.**
- Uses Atkinson Hyperlegible, a typeface designed for low-vision readers.
- When you post, 2–4 made-up friends react. They choose replies by keyword (garden, grandkids, baking, birthday, weather…), so there is no AI service or API key.
- Name, posts, likes, comments and (downscaled) photos are saved in `localStorage`. The only network request is loading fonts.

---

## Day 3 — Silverbench

**Live:** https://billyl0uis.github.io/30dayassignment/silverbench/ · **Folder:** `silverbench/` · **Stack:** one HTML file, 2D canvas + three.js

**What it is.** A jeweller's bench simulator for sterling silver. Cut sheet, wire and tube; flux, solder, rivet, pickle and polish on a soldering board. Guided lessons cover a soldered bail, a three-knuckle hinge and a riveted pivot, and a 3D **Mechanisms** tab shows how hinges, box clasps, toggles, rivets and spinner rings work, with a slider and an exploded view.

**How it works.**
- **Heat model:** every piece has a temperature and a heat capacity from its volume. The torch deposits heat with a Gaussian falloff, touching pieces conduct heat, and hot pieces lose heat by convection and radiation. Real bench rules emerge on their own: small parts heat fast and solder flows toward heat.
- **Solder:** hard, medium, easy and extra-easy have their real flow points (788 / 754 / 718 / 688 °C), and re-heated joints re-flow, which is why you step down from hard to easy.
- **Chemistry:** flux goes wet → bubbling → crusty → glassy at 595 °C; unfluxed metal oxidises; sterling sweats at 802 °C and melts at 893 °C.
- A wire through tube knuckles soldered to two pieces becomes a working hinge; one rivet pivots, two rivets lock.

---

## Day 4 — Foldline

**Live:** https://billyl0uis.github.io/30dayassignment/foldline/ · **Folder:** `foldline/` · **Stack:** one HTML file, 2D canvas + three.js

**What it is.** A fold-forming simulator and design bench, inspired by Greg Greenwood's fold-formed metalwork (the technique was developed by Charles Lewton-Brain). Design a blank and its fold line, then anneal, fold, forge the edge, anneal and open it, and watch the form rise in 3D. Starts include a curling leaf, an arched shell, a fiddlehead and an off-axis kite.

**How to use.** Design the blank and drag the fold line → **Fold it** → drag along the folded edge to hammer it (coloured by hardness; the hammer rings higher as it work-hardens) → anneal → use the Open slider. **Pattern SVG** downloads a 1:1 blank with forging marks to make in real metal.

**How it works.**
- **Stretch model:** the fold edge is split into bins; each blow adds strain. A stretched edge is longer than the metal behind it, so the packet curves (curvature ≈ strain ÷ depth of the hammered band).
- **Work hardening:** copper, brass, sterling and fine silver harden at different rates. Hitting spring-hard metal cracks it; annealing softens it and leaves firescale to pickle off.

---

## Day 5 — Goblet Works

**Live:** https://billyl0uis.github.io/30dayassignment/goblet-works/ · **Folder:** `goblet-works/` · **Stack:** one HTML file, three.js

**What it is.** A 3D glassblowing sandbox for goblets: gather, blow a bubble, pinch a jack line, pull a stem from a hot bit, paddle a foot, transfer to the punty, open the rim and anneal. Glass only moves while it glows, so you keep returning to the glory hole. Finished pieces are judged (coupe, flute, wine goblet — or "vase" / "paperweight") and kept on a shelf.

**Controls.** G gather, B blow, R reheat, T turn, N hot bit, X transfer, A anneal; tools J jacks, P tweezers, F paddle, K block, O open, S shears.

**How it works.**
- **Lathe model:** the piece is a stack of rings, each with outer radius, bubble radius, temperature and colour. Every tool conserves each ring's volume π(R² − r²)·dz, so squeezing lengthens the glass and blowing thins the wall.
- **Heat & cracking:** thin walls cool fastest, the pipe draws heat out, and working below ~545 °C or reheating from cold builds stress until it cracks.
- **Blowing** follows hoop stress (∝ r / wall), so hot thin spots run away and can blow out; when the pipe stops turning, gravity bends the glass and the lean stays in the finished piece.

---

## Day 6 — Clean Bones

**Live:** https://billyl0uis.github.io/30dayassignment/clean-bones/ · **Folder:** `clean-bones/` · **Stack:** one HTML file, vanilla JS + SVG

**What it is.** A quiet, slightly gross osteology prep game. A rabbit skeleton arrives roughly defleshed but dirty; the goal is a clean, white, complete, museum-quality skeleton without losing a tooth or ruining the bone.

**Stages.** (1) Tissue removal by dermestid beetles, superworms or maceration, each with real trade-offs; (2) degreasing; (3) whitening with peroxide, sun or bleach; (4) drying and laying out the bones on their outlines; then grading on cleanliness, whiteness, intactness, smell and time — and a view of the specimen six months later.

**How it works.**
- Specimens are data (`SPECIMENS`): each bone has a shape, pose, slot group and starting tissue, grease, stain and dirt. Adding an animal means adding an object.
- Treatments (`PROC`) each run a `tick(hours)` in half-hour steps; events such as rancid water, a lost tooth or mould come from the same ticks.
- Textures are painted on a canvas at load and used as SVG pattern fills. **Field notes** unlock as you use each method and explain how it is done for real.

---

## Day 7 — Carcass

**Live:** https://billyl0uis.github.io/30dayassignment/carcass/ · **Folder:** `carcass/` · **Stack:** one HTML file, vanilla JS + canvas

**What it is.** A natural-history prep simulator that starts where real preparation starts: a whole raccoon. You take it from carcass to catalogued skeleton — skinning, gutting, defleshing, bagging the small bones and weeks of maceration. Mistakes are permanent and carry forward; some (grease, bleach damage) only appear at grading.

**Stages.** Prep and PPE → skinning (cut speed is depth) → evisceration → gross defleshing → bone inventory (some scraps are tissue that looks like bone) → final tissue removal (beetles, maceration, burial or simmering) → specimen card with a grade and a preparator's note for every mistake.

**How it works.** `ANIMALS`, `DECOMP`, `MISTAKES` and `METHODS` are data tables, so new animals and methods are added as entries. Each mistake has a cause, a fix, a penalty and flags for hidden or safety issues. Stages 7–10 (dry-fit, degrease, whiten, finish) are still stubs.

---

## Day 8 — Vitrigraph Lab

**Live:** https://billyl0uis.github.io/30dayassignment/vitrigraph-lab/ · **Folder:** `vitrigraph-lab/` · **Stack:** plain JS modules, canvas

**What it is.** A learning game about vitrigraph kiln work, built as a bonus module for my murrini/cane design app *Before The Heat*. A vitrigraph is a kiln with a hole in its floor; glass flows out of a pot and you pull it by hand into stringer, cane, ribbon or coils.

**How to use.** **Load** the pot with chunks, frit or scrap (rings and wedges set the cross-section pattern) → **Heat** the kiln (a flow meter shows stiff / taffy / honey / runny) → **Pull** (speed and heat set the diameter; too fast tears it) → **Result:** chop the strand to see each slice as murrini, with a short debrief. Challenges unlock in order, ending with a recipe-match puzzle.

**How it works.** `model.js` is a pure flow model with no DOM. Every number is a placeholder in `config.js`, and every assumption is listed in `KNOWN_UNCERTAINTIES.md`. It mounts into Before The Heat with `VitrigraphLab.mount(el, { embedded: true })`.

---

## Day 9 — Glass Mash

**Live:** https://billyl0uis.github.io/30dayassignment/glass-mash/play/ · **Folder:** `glass-mash/` · **Stack:** Vite + TypeScript + three.js

**What it is.** A sketchbook for glass forms: draw a shape flat and it inflates into a 3D glass object. Each new shape overlaps the last so they can melt together, be carved out, or kept apart.

**How it works.** Each piece becomes a distance field; fields are combined with a smooth minimum ("gooeyness" controls how much melted pieces slump together) and re-meshed with surface nets. While dragging it drops to draft quality, then sharpens on release.

---

## Day 10 — Glass Blocks

**Live:** https://billyl0uis.github.io/30dayassignment/glass-blocks/play/ · **Folder:** `glass-blocks/` · **Stack:** Vite + React + three.js (react-three-fiber)

**What it is.** Build glass objects from shape presets that stack on a centre axis the way a piece goes together at the bench (foot → stem → bubble → neck → lip), stretch, squash and taper them, and see them rendered as glass.

**Features.** Drag handles or type sizes (`3 1/2`, `9cm`); free placement with a gizmo; per-part colour, transparency, frost and iridescence, with transparent glass deepening where it is thicker; a drafting-style views sheet with dimensions and a scale bar; undo/redo; autosave and `.json` files.

**How it works.** The design is an ordered list of steps that is replayed to build the scene, so undo/redo just moves a cursor through the list. Most shapes are profiles spun on a lathe and every mesh carries its volume.

---

## Day 11 — Glass CAD

**Live:** https://billyl0uis.github.io/30dayassignment/glass-cad/play/ · **Folder:** `glass-cad/` · **Stack:** Vite + React + TypeScript, three.js, manifold-3d, Zustand

**What it is.** Part CAD, part playground for glass: size parts exactly in inches or centimetres, stack and array them, cut, melt, shell and deform them, see them as glass, and print a measured shop sheet.

**Features (all six planned steps built).** Exact-size presets; stacks and arrays with a feature tree and undo/redo; booleans and shelling via manifold-3d; melt with smooth fillets; organic and hand-drawn parts (revolve, extrude, inflate); deforms (pinch, ribs, twist, sag, bend); glass finishes; printable shop sheet with orthographic views; STL/OBJ/GLB export and STL/OBJ import.

**How it works.** The design is a plain JSON document in millimetres; an engine replays the operation list into bodies with caching. Order in the tree matters as it does at the bench (shell and melt before deform). Tests cover the dimension and volume maths.

---

## Day 12 — Jackline

**Live:** https://billyl0uis.github.io/30dayassignment/jackline/play/ · **Folder:** `jackline/` · **Stack:** Vite + React + three.js

**What it is.** Draw half the profile of a vessel and it spins into a hollow 3D glass piece (named after jacks, the tool that shapes a vessel's profile). Starting forms include tumbler, wine glass, mug, pitcher, bowl, bud vase, carafe and bottle.

**Features.** Profile sheet on a 1 cm grid; 3D view with cutaway; wall thickness, solid base, handle and spout; **Sculpt** moves (optic ribs, twist, paddled sides, handkerchief rim, lean, wobble); measures (capacity, weight, opening, tipping angle); "Will it work?" checks for walls, cleaning, grip, pouring and stability; a printable 1:1 profile template and a third-angle views sheet.

**How it works.** Volumes use Pappus's theorem on the section polygon, so capacity and weight are exact for the drawn shape (soda-lime glass at 2.5 g/cm³). Sculpted pieces are measured from the mesh with signed tetrahedra. Tip angle is checked in every direction as atan((foot reach − COM offset) / COM height). Jackline's maths is reused by Bits and Assembly.

---

## Day 13 — Glass Finder

**Results page:** <https://claude.ai/artifact/Wo8QjNoi2NP9DwsyZznYQQ?sk=XlOZnQC4Rpv0byH5ArMCqg> · **Folder:** `glass-finder/` · **Stack:** Python scrapers

**What it is.** A search for used glassblowing equipment. It checks Craigslist and eBay for listings near New York and Green Bay and puts the matches on one page I can filter. Each listing says whether it's local pickup or ships to you.

**How it works.** Each run is saved to `glass-finder/output/` as `results.json`, `results.csv` and a `results.html` page. `seen.json` remembers listings already found, so a new run can tell what's new.

---

## Day 14 — Finial + Flacon

Two vessel planners built together on the same day. Finial came first, and Flacon reuses its vessel core.

**Finial live:** https://billyl0uis.github.io/30dayassignment/finial/play/ · **Folder:** `finial/` · **Stack:** Vite + React + Tailwind + three.js (same stack as Before The Heat)

**Finial — what it is.** A planning tool for hand-blown lidded jars (a finial is the knob on top of a lid). Draw body and lid profiles, set wall thickness, check lid fit, capacity and weight, and print a one-page shop sheet for the bench.

**Finial — features.** Per-point wall thickness with warnings for sudden jumps; three lid fits (flange, gallery, skirt) with the gap you set and where the lid actually rests; colour zones with COE-mismatch warnings; an editable process plan; a printable scaled, dimensioned shop sheet; `.finial.json` files and presets.

**Finial — how it works.** The inside wall is the outside line offset by the local thickness. Volumes and centres of mass use Pappus's theorem; tests check it against a cylinder (exact), a sphere (within 0.01%) and a hollow shell. Anything that should come from a real source (density, COE, lid gap) is an editable value, not a built-in fact. The `src/core/` vessel core is written to be reused, and Flacon does.

**Flacon live:** https://billyl0uis.github.io/30dayassignment/flacon/play/ · **Folder:** `flacon/` · **Stack:** Vite + React + three.js, shares Finial's core

**Flacon — what it is.** A planning tool for hand-blown perfume bottles: draw the body, size the neck from a ground stopper, cork or bought hardware, check capacity in ml with a fill line, resize to a target capacity, and flag a heavy base or thin neck.

**Flacon — features.** Closure panel with a to-scale stopper drawing and dauber reach; target-capacity solving (scale whole body, width or height while the neck stays sized to its closure); risk checks against limits you set; a views sheet (front, side, top, section) as SVG or PNG.

**Flacon — status.** Usable first version for round bodies. Not yet: oval sections, stopper in 3D, decorative zones on screen, file save/open.

---

## Day 15 — Pulled Pony

**Live:** https://billyl0uis.github.io/30dayassignment/pony/ · **Folder:** `pony/` · **Stack:** one HTML file, canvas

**What it is.** A one-page hot-glass toy: pull legs, neck, head and tail from a gather on the punty before it cools, reheat in the glory hole, and anneal the finished pony to a PNG.

**How it works.**
- The glass is a chain of slices; stretching a slice spreads its glass along its length, so pulls thin out. Dragging uses a two-pass FABRIK solve; the tip moves as easily as the hottest link allows, but the chain is only as strong as its coldest link.
- Hot glass creeps like a viscous beam: each joint bends at a rate set by the weight and lever arm beyond it and the slice's thickness⁴. The bench rolls automatically so sag can't wind a leg around the body.
- Heat flows along the glass; glass left too cold shatters, breaking at the weakest (thin and cold) point.

---

## Day 16 — Paint Mixer

**Live:** https://billyl0uis.github.io/30dayassignment/paint-mixer/ · **Folder:** `paint-mixer/` · **Stack:** plain JS modules, Web Workers, PWA

**What it is.** Tells a painter how to mix a target colour using only the opaque paints they own (oil, acrylic, gouache). Works offline on iPhone (Add to Home Screen); photos never leave the device.

**How to use.** (1) Build a palette from a 277-paint library and photograph a swatch sheet so the app measures your actual paints; (2) load a reference photo and tap a colour; (3) get recipes in whole parts from 1–4 paints, then photograph your mix and get told how to fix it ("a little lighter, add 1 part Titanium White").

**How it works.** Mixing is predicted with spectral.js (Kubelka–Munk), never by averaging RGB. Colour difference is CIEDE2000, tested against the Sharma (2005) reference pairs. 65 tests (`node --test tests/`).

---

## Day 17 — Hot Shop Atlas

**Live:** https://billyl0uis.github.io/30dayassignment/hot-shop-atlas/ · **Folder:** `hot-shop-atlas/` · **Stack:** static site, Leaflet + OpenStreetMap

**What it is.** A free map and directory of US glass studios — hot shops first, plus flameworking, kiln and neon — drawn as a glass colour-bar chart where every studio is a numbered swatch (e.g. HS-032). Search, filter, share links and "Near me".

**How it works.**
- Every studio is one entry in `studios.json`, each checked against the studio's own website (50 published). Candidates from the Glass Art Society lists and regional sources wait in `candidates.json` until reviewed.
- **Privacy:** home studios get an approximate pin rounded to ~1 km and no street address; "Near me" never stores or sends your location; the site links to studios' work but never loads their images.

---

## Day 18 — Armature

**Live:** https://billyl0uis.github.io/30dayassignment/armature/play/ · **Folder:** `armature/` · **Stack:** Vite + TypeScript + three.js, Vitest

**What it is.** Build a sculpture from a metal frame (rods, bends, panels, cages) and glass parts (hung on clips, bolts and wire wraps, or blown into a wire cage), then check whether it would hold together. For glass and metal students; estimates for planning, not an engineering sign-off.

**How it works.**
- **Blowing into a cage:** for each direction from the bubble's centre the app finds the nearest wire; the glass stops on wires and pillows out between them, more where gaps are wider. Volume is conserved so the wall thins, and the blow stops at a 1 mm wall.
- **Capture:** the glass is captured if its silhouette is wider than every opening in the cage.
- Six structural checks plus capture, each with a one-sentence reason; all thresholds are adjustable settings. Physical constants live in one file with sources.

---

## Day 19 — Assembly

**Live:** https://billyl0uis.github.io/30dayassignment/assembly/play/ · **Folder:** `assembly/` · **Stack:** Vite + React + three.js

**What it is.** Make a set of glass parts (blown forms from Jackline profiles, solid shapes, cane rods), arrange them into one group sculpture in 3D, and check weight, footprint, contacts, tipping, sliding, hanging points and annealer fit.

**How it works.**
- **Placement** uses depth maps on a 2 mm grid, so "lower until it touches" is one max() over overlapping cells — no physics engine.
- **Live checks** (~10 ms per drag on 12 parts): tipping (centre of mass vs. the hull of contact patches), sliding (friction cones), leaning (ladder statics), bare glass contacts, hanging-point load vs rating, floating parts, annealer fit, thick sections.
- Every assumption is in `src/core/assumptions.js` with its source and status.

**Status.** Step 3 of 5: parts, arrangement and checks are done; coloured light and presets are still to come.

---

## Day 20 — Mass

**Live:** https://billyl0uis.github.io/30dayassignment/mass/ · **Folder:** `mass/` · **Stack:** plain JS modules + three.js

**What it is.** A solid hot-glass sculpting simulator. Shape a gather with pull, pinch, twist and paddle tools, watch transparent colour deepen where the glass is thickest, and check whether the piece could really be made, stood up and annealed.

**How it works.**
- The glass is a signed distance field on a 128³ voxel grid (a 24 cm cube), meshed with surface nets. Each voxel also carries a colour index, so colour moves with the glass.
- The piece cools as you work and sags under gravity; reheat to keep going. Undo history covers every operation.
- **Checks** use an interior distance transform to find thickness everywhere, flagging thin necks next to much thicker glass, support, and the thickest section for annealing. Clicking a check turns the camera to the problem.

---

## Day 21 — Bits

**Live:** https://billyl0uis.github.io/30dayassignment/bits/play/ · **Folder:** `bits/` · **Stack:** Vite + React + three.js, imports Jackline's code

**What it is.** Plan the hot-applied elements on a blown vessel before going to the bench — prunts, raspberry prunts, lily pads, threading, coils, applied feet, wings, handles and pulled lips — and see what each does to the weight, balance and tipping, empty or full of water.

**Features.** Click to place bits on the 3D body; a working-order list in bench order; empty vs filled readout (mass, centre of mass, minimum tip angle) with a fill slider; six heuristic checks (bit vs wall, too thin, snag/break-off, glass compatibility, annealing thickness, stability), each showing its numbers and a "why?"; presets (Roemer, threaded tumbler, lily-pad pitcher, winged goblet, coiled bowl); a printable views sheet with a bit schedule.

**How it works.** Every volume comes from a closed mesh (signed-tetrahedra sum); bits are measured only where they stand proud of the wall so no glass is counted twice. With liquid, the water stays level as the piece tilts, computed by slicing the cavity into circular segments; tests check this against the known cylinder result. All thresholds live in one config file, marked as placeholders to calibrate from bench experience.

---

## Day 22 — Cricket's Skull

**Tools:** Python with pydicom, a 3D slicer

**What it is.** Turning a scan of our family cat Cricket's head into a 3D-printable model of the skull. This day went into saving several days of earlier work in the 3D slicer and cleaning it up into a printable file.

**How it works.** pydicom reads the scan's DICOM image slices, the slicer turns the stack into a 3D surface, and the cleanup leaves only the skull so it can be printed. The renders show it from underneath, the side, face-on and at three-quarters.

![Cricket's skull from four views](doc-images/cricket-skull-views.png)

---

## Day 23 — Pulled Plain Cane

**Medium:** hot glass

**What it is.** Pulling plain (single-colour) cane at the furnace to stock up for later designs. Plain cane is the basic building block for the patterned cane and murrini that Before The Heat and Vitrigraph Lab plan on screen.

![Bundle of pulled orange cane](doc-images/plain-cane.jpg)

---

## Day 24 — Claude Connectors Request

**What it is.** Asking Ricky about getting connectors for Claude, so the tools I build with could reach the other apps and services I use for school.

---

## Day 25 — Glass Sketchbook

**Live:** https://billyl0uis.github.io/glass-sketchbook/ · **Source:** https://github.com/billyl0uis/glass-sketchbook (its own repository) · **Stack:** single HTML file + three.js

**What it is.** A 3D sketchbook for planning furnace-blown glass. Draw one side of the bubble and it spins into the full form, then paddle it flat, square it up, add bits (spikes, pulled horns, spouts), cut an opening with a fire-polished or ground lip, add a jaw kickstand, and pick colours and wraps. There is also a solid curl for hot-sculpted work, a gallery of 21 starting forms, and a photo of a pencil sketch can be traced over. It exports an orthographic drawing sheet (front, side and top at one true scale, with real dimensions) as a PNG.

![A Glass Sketchbook drawing sheet](doc-images/glass-sketchbook-sheet.png)

**How it works.**
- Blown forms are a lathe (a spun profile); "square up" uses a superellipse and "paddle flat" scales the depth.
- Openings clip the mesh against a plane facing any direction, splitting triangles at the cut, and the cut edges are chained into rim loops that get a lip.
- The piece is tipped (found by bisection) until both the jaw and the body touch the table.
- The drawing sheet uses orthographic cameras that share one scale; the outline style inks wherever the part changes or the surface folds.
- Undo and redo keep up to 100 snapshots, and the last design is saved in `localStorage`.

---

## Day 26 — French Curves

**Medium:** 3D printing

**What it is.** 3D printing a set of French curves, the drafting templates used to draw smooth curves by hand. They help with drawing curved profiles like the vessel outlines in Jackline and Glass Sketchbook.

---

## Day 27 — Scholarship Application

**What it is.** Writing and submitting a scholarship application.

---

## Day 28 — Tab Shelf

**Live:** https://billyl0uis.github.io/30dayassignment/tab-shelf/ · **Folder:** `tab-shelf/` · **Stack:** plain HTML/CSS/JS web app + a Chrome extension

**What it is.** Save every Chrome tab in one click so quitting or restarting Chrome never loses them. Sort tabs onto named shelves ("School", "Inspo"), search, merge duplicates, and reopen a whole session in its original windows.

**How it works.**
- A tiny extension (permissions: `tabs`, `storage`, `alarms` only — no page access) saves snapshots and auto-saves every 30 minutes. Only the Tab Shelf page can talk to it.
- Duplicates match when addresses differ only by `www.`, a fragment, a trailing slash or tracking parameters.
- **Privacy:** tabs live only in the browser and in exported `.json` backups; `.gitignore` blocks backup files from being committed. A strict Content Security Policy means no outside scripts and no network requests from code.

---

## Day 29 — Cat video tests

**Watch:** <https://drive.google.com/drive/folders/1PAls5mAbVUUzq2ZGoyNYmyooQQN7RP7G?usp=drive_link> · **Tool:** Higgsfield (AI video generation)

**What it is.** Two short test videos of a cat made with AI video generation: "HFboomwalk" and a house cat as an elite special-forces operative.

---

## Day 30 — Specimen Wall

**Live:** https://billyl0uis.github.io/30dayassignment/specimen-wall/ · **Folder:** `specimen-wall/` · **Stack:** one HTML file, no libraries; designed first in Paper

**What it is.** The whole month laid out as one display. Every day is a tile on a single wall, re-shot and dithered in two tones in the colour of its material (glass, metal, bones, paint, tools, hands-on, life), with its date, a one-line description and a link to play or open it. Days without a picture (24, 26, 27, 29) get a plate with the day's number, and day 30 closes the wall as a full-width tile showing a miniature of the wall itself.

**Features.**
- A tally across the top with one mark per day, coloured by material, that jumps to that day's tile.
- Filter chips that show only one material at a time.
- Days 22 and 23 (the skull scan and the pulled cane) open their photos.
- Laid out for a projector at full width, and reflows to fewer columns on tablets and phones while keeping the days in order.

**How it works.** The tiles and text come from `presentation/days.json` (one entry per day). Each screenshot was cropped to 4:3 and dithered with an 8×8 ordered (Bayer) pattern in headless Chrome. The layout was designed as a Paper artboard, then checked by two separate design reviews (one of the web page, one of the artboard); fixes from those reviews, such as keeping tiles in order on smaller screens, a shorter phone header and a full legend, were then applied.

---

## Additional project — Gaffer Glass

**Folder:** `gaffer-glass/` · **Run:** `npm install && npm run dev` · **Stack:** Vite + TypeScript + three.js, no game engine

**What it is.** A furnace glassblowing game. Pick what you're making, follow its step goals at the bench (gather, glory hole, marver, block, blow, jacks, punty transfer), knock it off into the annealer, then price it in your cabinet for visitors or deliver it to a commission. Earnings buy colours and tools; the goal is saving $1,000 toward your own furnace.

**How it works.** A pure simulation (`src/sim/`, no DOM) runs in fixed 1/60 s steps, so pieces behave the same at any frame rate. Every tunable number is in `src/config.ts`. Tests make a tumbler, paperweight and bowl from start to finish and trigger every fail state (blowout, drop, cold crack). Buttons ask the same `canHold`/`canTap` as the sim, so a disabled button always explains why.

---

*Every project's own `README.md` has full run instructions and more detail.*
