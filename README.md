# AR Makeup Studio

A live augmented-reality makeup try-on that runs entirely in the browser.

**Live demo:** https://meer54.github.io/AR-Make-up/

## Features

- Live webcam mirror or selfie upload, with 468-point face tracking (MediaPipe Face Mesh)
- Lipstick, blusher, eyeshadow, brow tint and foundation, each with shades, intensity and finish (matte, satin, sheer, gloss, shimmer)
- Skin smoothing for foundation
- Lookbook presets with one-click looks
- Draggable before/after split view
- Daylight, studio and evening lighting
- Shade inspector and a sample shopping bag
- Snapshot of your look as a PNG

Nothing is uploaded: camera frames and photos stay on your device.

## Run locally

Open `index.html` in Chrome, Edge or Safari, or serve the folder:

```
python3 -m http.server
```

then visit http://localhost:8000. The camera needs `https://` or `localhost`.

Shades and prices are sample data for the demo.
