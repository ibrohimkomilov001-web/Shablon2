# Laocoön — Bronze and Time

A scroll-driven WebGL landing page. Everything it needs is in this repository; it makes no requests to outside sites.

## Files

| Path | What it is |
|------|------------|
| `index.html` | The whole page: markup, styles and scripts |
| `assets/bronze_horse.glb` | The 3D bronze horse model |
| `assets/1.png` | The editorial image in the "Marble" section |
| `vendor/three/` | Three.js r0.160.0 (`three.module.js`, `GLTFLoader.js`, `BufferGeometryUtils.js`), MIT licence |
| `fonts/` | Italiana, Outfit and Playfair Display (`.woff2`) with `fonts.css`, from Google Fonts, SIL Open Font Licence |

## Running it

Browsers do not load modules or the 3D model from a page opened straight from disk (`file://`), so serve the folder over HTTP:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Or publish it with GitHub Pages: Settings → Pages → Deploy from branch `main`, folder `/ (root)`.
