# Realistic 3D Valley

A code-only three.js golden-hour mountain valley: reflective lake, cliff
waterfall, alpha-cut pine forest, snowy ridged mountains, log cabin with
glowing windows, and a dense field of wildflowers in the foreground
(white, yellow, pink, purple, poppy and cornflower drifts). No models, no texture
files — every texture is drawn in code.

Built with ten realistic-3D techniques: displacement, procedural textures, alpha-cut foliage, instancing,
soft shadows, subsurface scattering, planar reflection, animated normals,
volumetric fog, emissive + bloom.

## Run

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Drag to look around, scroll/pinch to zoom. Light presets: Golden hour,
Midday, Dusk.

## Structure

- `index.html` — page shell and UI
- `css/styles.css` — styles
- `js/app.js` — the valley scene
- `js/three.min.js` — three.js (vendored)
