# 🏗️ Pio Construction

<p align="center"><img src="logo.png" alt="Pio Construction logo" width="320"></p>

A 3D skyscraper-building game that runs entirely in your browser. Build towers from concrete blocks, floor slabs, columns, structural cores, glass curtains, and spire caps — then keep them standing.

## Play

Open `index.html` in any modern browser (needs internet once, for the Three.js CDN). No install, no build step.

## Features

- **12 structural piece types** — blocks, floor slabs, columns, cores, glass, rectangles, triangle pyramids, pyramids, hexagon/pentagon/octagon prisms, and a curved spire, each with real footprints, heights, and mass
- **Colour picker** — paint newly placed pieces any colour, or reset to defaults
- **Size control** — scale any piece from 0.5× to 3× (cost scales with volume)
- **Support structures** — steel beams that span between towers, truss panels, wide foundations, and tall masts; pieces stay up on as little as a 1×1 solid contact
- **Distraction-free dragging** — the UI fades out while you orbit or pinch, and comes back when you let go
- **Structural simulation** — every piece needs support beneath it; cantilever too far and weak sections collapse with physics
- **Stability meter** — aspect ratio + overhang analysis, live as you build
- **Free Build mode** — unlimited budget, calm skies
- **Objective mode** — $1,500 budget, reach 50 m, survive windstorms that tear off weakly supported sections
- **Location scenarios**:
  - 🌊 **Tokyo Waterfront, Japan** — tsunamis wash away solid pieces below the wave; build on open piers (columns, beams, trusses, masts) and reach 45 m across 3 waves
  - 🏜️ **Weak Soil, Jeddah** — slender pieces sink under their own weight on soft ground; spread loads with slabs and foundations, survive tremors, reach 40 m
  - 🏙️ **Tight City Plot** — a 16×16 m lot with constant windstorms; reach 50 m and ride out 2 storms
  - 🪨 **Cliff Top, Madeira** — the plot ends at a sheer cliff over the Atlantic; cantilever a platform past the edge (no ground beyond!), then reach 40 m through 2 Atlantic storms, with clouds drifting below
- **Orbit camera**, ghost preview with valid/invalid highlighting, rotate, undo, demolish with 50% refund
- **Project saver** — save multiple named projects with full state (mode, scenario, budget, pieces), load or delete them any time
- **Scenario scenery** — Tokyo gets an ocean, beach, palm trees and fishing boats; Jeddah gets rolling dunes under a desert sky; the Tight City Plot is hemmed in by neighbour towers
- **Autosave** to localStorage, sound effects, day-lit scene with drifting clouds

## Controls

| Input | Action |
|---|---|
| Left click | Place / demolish |
| 1–9, 0, Q, E, F, G, V, B, N | Select piece |
| R | Rotate piece |
| [ / ] or Size − / + | Shrink / grow pieces (0.5× – 3×) |
| X | Demolish tool |
| U / Ctrl+Z | Undo |
| Left-drag / Middle-drag | Orbit / pan |
| Wheel | Zoom |
| H | Help |
| T / 🧱 button | Show/hide piece bar |
