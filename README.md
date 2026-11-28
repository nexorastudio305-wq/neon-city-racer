# Neon City Racer

A starter 3D browser racing game using Three.js.

## Run locally
Use a local server (ES modules do not reliably run from file://):

```bash
python3 -m http.server 8000
```
Then open http://localhost:8000.

## Publish on GitHub Pages
1. Create a public repository named `neon-city-racer`.
2. Upload `index.html` to the repository root.
3. Open Settings → Pages.
4. Choose Deploy from a branch, branch `main`, folder `/ (root)`, then Save.
5. Open the published Pages URL after deployment completes.

## Controls
W / Up: accelerate · S / Down: brake · A/D or arrows: steer · Space: handbrake.
Touch controls are shown on small screens.

This is a playable prototype with procedural city geometry and simple obstacle handling, not a finished AAA game. Three.js is loaded from jsDelivr, so an internet connection is required. Performance depends on the device.
