# Telegram Scroll Landing

Russian-language landing prototype with an Apple-inspired minimal layout, Telegram-blue accents, a scroll-driven Three.js sphere and GSAP reveals.

## Run locally

Serve the folder with a local web server (ES modules don't work reliably when opened as a file):

```bash
python -m http.server 8000
```

Open http://localhost:8000

## Included

- Intro and brief Telegram overview
- Short 1.8-second opening scroll pause
- Three.js blue sphere and white paper-plane mark
- Scroll-linked movement / rotation
- Founder section, biography, feature cards and Telegram CTA
- Responsive layout

## Pavel Durov model

Fab listing supplied for the project: https://www.fab.com/listings/a8053d7f-aa9b-42d2-9009-438a35273ca0

The listing URL isn't a direct `.glb` / `.gltf` asset URL. The current CSS figure is a temporary stylized placeholder, not the Fab model or an accurate likeness. Once the licensed model is downloaded/exported, add it under `public/models/` and load it with Three.js `GLTFLoader`; then pose the rig chest-up and animate its rotation/reveal.

## Stack

- HTML, CSS, JavaScript ES modules
- Three.js and GSAP / ScrollTrigger via CDN
