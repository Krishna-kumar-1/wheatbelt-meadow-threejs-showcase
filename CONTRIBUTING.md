# Contributing to Wheatbelt Meadow

Thanks for your interest in this Three.js meadow. This is a small, single-file showcase, so contributions are simple — but a few ground rules keep the scene fast and coherent.

## Running it locally

No build step and no dependencies to install. Either:

- Open `index.html` directly in a WebGL2-capable browser, or
- Serve the folder with any static server, e.g. `npx serve .` and open the printed URL.

Three.js loads from a CDN, so an internet connection is required on first load.

## Project structure

| Path | What it is |
| --- | --- |
| `index.html` | The entire scene: Three.js setup, grass/water/sky shaders, terrain, trees, hero |
| `assets/` | Supporting assets loaded by the scene |
| `docs/` | Screenshots used in the README |
| `icon.webp` | Project icon |

## Guidelines

- **Keep it one file.** The showcase is intentionally a single `index.html` so anyone can read the whole scene top to bottom. Please don't split it into modules or add a bundler.
- **Respect the performance budget.** The meadow renders ~68,000 instanced grass blades. New geometry should be instanced or merged, not added as thousands of individual meshes. If your change adds draw calls, say so in the PR.
- **One sun, one look.** Lighting is built around a single directional sun with matching sky, fog, and water glint. Changes to light direction or colour should update all of them together.
- **Test the hero's sightlines.** The hero must stay readable above the grass from the default view — the grass coverage mask keeps his ring short. Check the default camera view after any terrain or grass change.
- **Screenshots help.** For visual changes, include before/after screenshots in the PR description (the `docs/` folder has the current reference shots).

## Pull requests

1. Fork the repo and create a branch from `main`.
2. Make one focused change per PR (a shader tweak, a terrain fix, a docs improvement).
3. Describe what changed and how you verified it — browser and GPU used, and whether frame rate held up.
4. Open the PR against `main`.

## Reporting issues

Open an issue with your browser, GPU, and a screenshot if the problem is visual. Performance reports should mention your device and the frame rate you see.

## Licence

Contributions are accepted under the repository's MIT licence (see `LICENSE`).
