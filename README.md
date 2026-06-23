# James Webb Space Telescope — Interactive 3D

A single-page, GPU-accelerated 3D model of the James Webb Space Telescope
(JWST), built with [Three.js](https://threejs.org/). Orbit the observatory,
zoom in on each assembly, and click any part to learn what it does.

![JWST](https://science.nasa.gov/wp-content/uploads/2023/06/webb-observatory-components-jpeg.webp)

## ✨ Features

- **Full observatory model** — 18-segment gold primary mirror (OTE), secondary
  mirror on a tripod, the ISIM instrument module, the five-layer sunshield, and
  the spacecraft bus with solar panels and high-gain antenna.
- **Click-to-explore** — raycast picking highlights a component and surfaces a
  fact panel (diameter, temperature, wavelength, etc.).
- **Exploded view** — separate the assemblies to see how the telescope stacks
  together.
- **Auto-orbit**, **toggle labels**, and **reset view** controls.
- **Crisp gold reflections** via an environment map + ACES tone mapping, on a
  field of ~10,000 stars.

## 🎮 Controls

| Action | Input |
| --- | --- |
| Orbit | Drag |
| Zoom | Scroll |
| Select a part | Click |
| Reset selection | Double-click / Reset View |

## 🚀 Run locally

It's a single static file — just open `index.html` in a browser, or serve it:

```bash
# Python
python -m http.server 8000

# or Node
npx serve
```

Then visit `http://localhost:8000`.

## 🌐 Deploy

This repo ships with a GitHub Actions workflow (`.github/workflows/deploy.yml`)
that publishes `index.html` to GitHub Pages on every push to `main`.

To enable:

1. Push this repo to GitHub.
2. **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Your site goes live at `https://<your-username>.github.io/<repo>/`.

## 🛠️ Built with

- [Three.js](https://threejs.org/) r160 (ES modules via CDN)
- OrbitControls, CSS2DRenderer, RoomEnvironment
- Vanilla HTML/CSS/JS — no build step, no dependencies

## 📄 Reference

Telescope diagram © NASA —
[science.nasa.gov](https://science.nasa.gov/mission/webb/).
