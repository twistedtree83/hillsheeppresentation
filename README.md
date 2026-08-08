# Hill Sheep — An Interactive Field Guide

A nine-scene, three-minute HTML field presentation about *Ovis lateralis*, the Australian hill sheep.

## View locally

From this folder, run:

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173`.

## Controls

- Use the visible arrow buttons, arrow keys, `Space`, `Page Up`, or `Page Down` to move between observations.
- Swipe vertically on touch devices.
- Press `M` or select **Audio** to enable the optional field soundscape. Audio is off by default.
- Each observation has one direct interaction: a lens, route, slope, scan, population switch, movement selector, risk dial, forbidden button, or final field search.

## Publish with GitHub Pages

1. Put `index.html`, `assets/`, `README.md`, and `.gitignore` at the root of the empty repository.
2. Push them to the `main` branch.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, then choose `main` and `/ (root)`.
5. Save. GitHub will provide the public presentation URL after deployment.

No build step or JavaScript framework is required.

