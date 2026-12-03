# 🏗️ Pio Construction

A 3D skyscraper-building game that runs entirely in your browser. Build towers from concrete blocks, floor slabs, columns, structural cores, glass curtains, and spire caps — then keep them standing.

## Play

Open `index.html` in any modern browser (needs internet once, for the Three.js CDN). No install, no build step.

## Features

- **12 structural piece types** — blocks, floor slabs, columns, cores, glass, rectangles, triangle pyramids, pyramids, hexagon/pentagon/octagon prisms, and a curved spire, each with real footprints, heights, and mass
- **Colour picker** — paint newly placed pieces any colour, or reset to defaults
- **Size control** — scale any piece from 0.5× to 3× (cost scales with volume)
- **Structural simulation** — every piece needs support beneath it; cantilever too far and weak sections collapse with physics
- **Stability meter** — aspect ratio + overhang analysis, live as you build
- **Free Build mode** — unlimited budget, calm skies
- **Objective mode** — $1,500 budget, reach 50 m, survive windstorms that tear off weakly supported sections
- **Orbit camera**, ghost preview with valid/invalid highlighting, rotate, undo, demolish with 50% refund
- **Autosave** to localStorage, sound effects, day-lit scene with drifting clouds

## Controls

| Input | Action |
|---|---|
| Left click | Place / demolish |
| 1–9, 0, Q, E, F | Select piece |
| R | Rotate piece |
| [ / ] or Size − / + | Shrink / grow pieces (0.5× – 3×) |
| X | Demolish tool |
| U / Ctrl+Z | Undo |
| Left-drag / Middle-drag | Orbit / pan |
| Wheel | Zoom |
| H | Help |
