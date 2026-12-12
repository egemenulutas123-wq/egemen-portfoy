[Türkçe](README.md) / **English**

# Egemen Ulutaş — Project Portfolio

**Pixel physics, dynamic lighting, and autonomous drone swarms. Three interactive projects on one page.**

[![Live portfolio · Vercel](https://img.shields.io/badge/Live%20portfolio-Vercel-171717?style=for-the-badge&logo=vercel&logoColor=white)](https://egemen-portfoy.vercel.app/en/)

Every push to `main` automatically deploys both language editions to Vercel.

![Desktop view of the English portfolio showing all three project cards](docs/screenshots/desktop-en.png)

## Purpose

The portfolio brings three browser-based projects together. Each card includes a real screenshot, a short description, the technology stack, and links to the GitHub repository and live demo.

| Project | What it does | Technologies | Demo |
| --- | --- | --- | --- |
| **Elemental Sandbox** | Experiment with 14 elements, particle physics, reactions, and heat diffusion. | TypeScript, Vite, Canvas 2D, TypedArray | [Open ↗](https://elemental-sandbox-three.vercel.app) |
| **LumaSprite Studio** | Draw layered pixel art, animate frames, generate normal maps, and preview live lighting. | TypeScript, Vite, Canvas 2D, WebGL2, GLSL | [Open ↗](https://lumasprite-studio.vercel.app) |
| **SwarmGCS** | Run a 12-drone simulation with waypoints, no-fly zones, formations, and live telemetry. | Python, FastAPI, WebSocket, React, TypeScript, Canvas 2D | [Open ↗](https://swarmgcs.onrender.com) |

## Portfolio stack

- **HTML5** provides the page structure, project cards, and image descriptions.
- **CSS** lays out the cards in three columns on desktop and one column on small screens. It provides keyboard focus indicators and respects reduced-motion preferences.
- **JPEG** keeps the project card screenshots compact.
- **Vercel** serves the static portfolio over HTTPS.

## Folder structure

```text
egemen-portfoy/
├── index.html                 # Turkish portfolio
├── en/index.html              # English portfolio
├── style.css                  # Shared styles and responsive layout
├── images/                    # Project card screenshots
├── docs/screenshots/          # Desktop and mobile captures in both languages
├── README.md                  # Turkish documentation
└── README.en.md               # English documentation
```

## Run locally

```sh
git clone https://github.com/egemenulutas123-wq/egemen-portfoy.git
cd egemen-portfoy
python -m http.server 8000
```

Open the [local English portfolio](http://127.0.0.1:8000/en/). Both editions share the same stylesheet and project screenshots.

## Mobile view

<img src="docs/screenshots/mobile-en.png" alt="Single-column mobile view of the English portfolio" width="390">
