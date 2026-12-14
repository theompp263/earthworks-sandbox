# Earthworks Sandbox

Earthworks — 3D heavy equipment terrain sandbox game

A browser-based 3D construction sandbox built with Three.js. No build tools required — just open `index.html`.

## Controls

| Key | Action |
|-----|--------|
| WASD | Drive vehicle |
| Mouse Drag | Rotate camera |
| Mouse Wheel | Zoom in/out |
| Space | Use tool / action |
| 1 | Dig tool |
| 2 | Raise tool |
| 3 | Smooth tool |
| 4 | Road tool |
| Q | Select Excavator |
| E | Select Wheel Loader |
| R | Select Dump Truck |
| T | Select Dirt Bike |
| F | Sell materials at plant |
| P | Save game |
| L | Load game |

## Equipment

- **Excavator** — Digs terrain, collects ore and rocks with bucket
- **Bulldozer** — Pushes dirt, flattens terrain
- **Wheel Loader** — Picks up material piles
- **Dump Truck** — Hauls materials, sell ore at processing plant
- **Dirt Bike** — Fast vehicle for dirt bike track

## Features

- Large deformable terrain with grass, dirt, sand, rocky mountain, and pond
- Ore crystals (blue) spawn in the mountain area
- Processing plant for selling ore and rocks
- Rock crusher converts rocks to gravel
- Gravel road placement
- Pond drainage quest — dig a channel toward the lower stream
- Dirt bike ramps and berms
- Quest tracker with rewards
- Money and material counters
- Save/Load with localStorage

## GitHub Pages Setup

1. Go to **Settings** → **Pages** in this repository
2. Under **Source**, select **Deploy from a branch**
3. Under **Branch**, select **main** and **/ (root)**
4. Click **Save**
5. Your site will be available at `https://theompp263.github.io/earthworks-sandbox/`

## Play Locally

Simply open `index.html` in a modern browser. No server required.
