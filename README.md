# Lumber Tycoon — browser game

A tycoon game that runs entirely in the browser, with no build step. Chop trees, haul the logs in your truck, sell the wood and reinvest in better tools, trucks and a sawmill.

**Play:** https://kevinmistrele.github.io/lumber-tycoon/ (3D) · [2D version](https://kevinmistrele.github.io/lumber-tycoon/index2d.html)

## Highlights
- **3D world** built with Three.js, with real-time physics (cannon-es) for logs and vehicles
- **Game loop & economy:** tools (axe, chainsaw…), upgrades, trucks and a sawmill to reinvest your earnings
- **NPCs and shops** with clickable 3D signs and dialogs
- **First-person controls:** WASD, Shift to run, Space to jump, mouse to aim and chop
- **Zero tooling:** a single HTML file each, dependencies loaded from a CDN

## Run locally
Open `index.html` in a browser, or serve the folder:
```bash
npx serve .
```

## Stack
JavaScript (ES modules) · Three.js · cannon-es · HTML/CSS
