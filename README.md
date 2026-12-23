# GeoAutoTrainer-WASM

## Release 0.1.0

- [Download the complete source ZIP](https://github.com/Morillas7/geo-autotrainer-wasm/releases/download/v0.1.0/geoautotrainer-wasm-0.1.0-fuentes.zip)
- [Zenodo archive and citation](https://doi.org/10.5281/zenodo.25548232)


GeoAutoTrainer-WASM trains a segmentation model on georeferenced terrain in a browser. Local GeoTIFF and GeoJSON files can be processed in a Web Worker and the output can be downloaded as GeoJSON. WebGPU is preferred with a WebGL fallback when available.

## Install and try the synthetic terrain

Use Node.js 20.19+ or 22.12+ and a recent browser.

    npm ci
    npm run dev -- --host 127.0.0.1

Open the URL printed by Vite. Choose **Cargar COG de ejemplo**, then the label button to load the synthetic mound labels. Train and run detection. The form also accepts a local single-band DTM and local polygon labels. Keep **Sin fondo** selected to avoid online basemap requests. URL import and external label services are optional. The model is trained locally from scratch.

## Reproduce the technical check

    npm run build
    node probar-browser.mjs

The Windows runner uses Chrome, optionally located via CHROME_BIN. It checks the built application, keeps the browser on loopback and runs the synthetic workflow. It writes JSON to evidencia/. For interactive testing, the smoke-test page is /investigacion/preparacion-publicacion/prueba-navegador/ on the local server. A valid FeatureCollection in EPSG:25830 is the endpoint. Candidate counts can vary across training runs.

The archived archaeological comparison in Gor is described by the companion software manuscript. Its imagery, records, predictions and checkpoints are excluded from this source release candidate. The technical fixture is generated entirely from formulas and synthetic labels. It does not measure archaeological accuracy.

The source code and scripts are MIT. The synthetic terrain and labels are CC BY 4.0. See LICENSE, LICENSE-DATA.md and RIGHTS.md.
