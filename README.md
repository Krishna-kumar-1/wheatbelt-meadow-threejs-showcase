# Wheatbelt Meadow — a Three.js showcase

A single-file, real-time 3D meadow built with [Three.js](https://threejs.org/) — golden wheatbelt grass moving in gust waves,
gum trees with full canopies, weathered boulders, a pond with sun glint and shore foam, and one sun driving the sky, light,
shadows and fog. A small red-cap hero idles, looks around and waves while the camera tours the scene on its own
(drag to look around yourself).

Built as the proof-of-craft showcase for the Krish Clips production pipeline — every technique here (instanced grass, procedural
terrain, one-sun lighting, real water behaviour) feeds the channel's 3D story Shorts: https://www.youtube.com/@KrishClips5000

![The meadow from the default view — hero standing clear of the grass](docs/meadow-wide.png)

![The pond — sun glint shifting across Gerstner waves, foam at the shore](docs/pond-glint.png)

![The hero in his clearing, full body clear above the short grass](docs/hero-clear.png)

![The hero mid-wave, hand beside his head](docs/hero-wave.png)

## What's inside

- **68,000 instanced grass blades** — narrow tapered blades (0.095 wide) in tufted clumps with varied heights and widths,
  root→tip colour gradient, per-blade hue jitter (golden / tan / pale, a few greener blades), and a minority (~12%) of taller
  flowering stalks that droop under their seed heads. A coverage mask keeps blades off the dirt path, out of the pond, and
  short around the hero (≈0.3 m in his ring with a cleared centre, rising to ~0.7 m in the far meadow), so the character
  always stands clearly above the grass. Wind = gust wave + sway + flutter in the vertex shader, each blade on its own phase.
- **Procedural terrain** — heightfield with a worn dirt path, rock on the steep slopes, fog for depth (backgrounds stay tack sharp; no fake depth-of-field blur).
- **Gum trees, grown not placed** — recursive branching with gnarl and lean, canvas-painted leaf cards, vertex-shader sway.
  Trees vary: deep-green, dry-golden, and a couple of bare dry-branch trees — never one identical tree everywhere — with full
  leafy canopies.
- **Weathered boulders** (1.8–3.3 m) scattered for weight, plus wild bushes and ground creepers gathered where wild plants
  actually grow: at boulder bases, tree bases, and along the path and pond edges.
- **Pond water** — Gerstner-style waves, shoreline foam, sun glint that shifts with the waves; the reflection Krish called "ekdam bawal".
- **One sun** — a single directional light whose direction is shared by the sky shader, the lighting, the shadows and the grass,
  so warm light and shadows always agree.
- **The hero** — a 3D ball-head character with a red cap who breathes, looks around, blinks and waves hello (hand stays beside
  his head, clear of his face, through the whole wave).
- **Drifting clouds and birds**, cinematic auto camera tour with eased moves.

## Run it

Open `index.html` in any modern browser (WebGL2). No build step, no server needed.

## Techniques & credits

- Grass system pattern adapted from [three-stylized](https://github.com/Steve245270533/three-stylized) by Steve245270533 (MIT) —
  instanced blades + shader wind, recoloured to a dry golden wheatbelt palette.
- Terrain, tree-growing and water approaches informed by the Three.js examples and community demos surveyed for this project
  (procedural grass fields, Gerstner ocean water, day–night colour math) — re-implemented here in this project's own code.
- Built with [Three.js](https://threejs.org/) (MIT).

## Licence

MIT — see `LICENSE`. Third-party techniques credited above keep their own licences.
## Repository layout

| Path | What it is |
| --- | --- |
| `index.html` | The whole scene — Three.js setup, grass/water/sky shaders, terrain, trees, and the hero |
| `assets/` | Supporting assets loaded by the scene |
| `docs/` | Screenshots used in this README |
| `icon.webp` | Project icon |
| `LICENSE` | MIT licence text |

## About the creator

Built by **Krish** ([@Krishna-kumar-1](https://github.com/Krishna-kumar-1)), a 3D animated Shorts creator working with Three.js + Blender pipelines. This meadow is the proof-of-craft environment behind the Krish Clips channel — the same instanced-grass, one-sun lighting, and water techniques feed the channel's 3D story Shorts.

![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![WebGL](https://img.shields.io/badge/WebGL-990000?style=for-the-badge&logo=webgl&logoColor=white) ![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)

- 🎥 Watch the Shorts: [@KrishClips5000](https://www.youtube.com/@KrishClips5000)
- 🧑‍💻 More projects: [github.com/Krishna-kumar-1](https://github.com/Krishna-kumar-1)
