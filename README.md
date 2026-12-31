# PIP — Living 3D Patchwork Mascot

An interactive, procedurally generated 3D patchwork plush mascot built in a single self-contained HTML file ([index.html](./index.html)). Everything — geometry, diamond quilt padding, 2048×2048 cloth and bump textures, linen stitches, fluff cones, woven side tag, studio lighting, and spring physics — is created in code using only [Three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js). No external images, models, or extra libraries.

![PIP — Living 3D Patchwork Mascot (Cheeky mood)](./assets/pip-cheeky.png)

## Features & Interactions

- **Pointer & touch tracking:** Glossy eyes with rolling spherical-cap pupils track the cursor or finger first on a fast spring; the body follows up to `±22°` yaw with subtle pitch and roll.
- **Idle wandering & sleep:** After `2.2s` idle, PIP glances around on its own. After `10s` alone, it falls asleep (eyelids sink, breathing slows and deepens) and wakes with a small startle hop when you return.
- **Click / tap jump:** Clicking or tapping outside the mood bar triggers an anticipation duck, jump, and soft landing with squash and stretch, swinging the woven `PIP` cloth tag.
- **5 moods:** Switch using the bottom pill bar or number keys `1`–`5` (`Sleepy`, `Cheeky` default, `Grumpy`, `Shy`, `Hyper`). Each mood adjusts eyelid posture, spring stiffness/damping, jump height, breathing speed, and blink cadence.
- **Reduced motion:** Respects `prefers-reduced-motion: reduce`, keeping only eye tracking and blinking.
- **Embeddable & savable:** Transparent WebGL canvas over a calm `#EDE6DA` backdrop with `preserveDrawingBuffer: true` so you can right-click and save a snapshot directly.

## Mood & Layout Previews

| Sleepy (`1`) | Grumpy (`3`) | Shy (`4`) | Mobile — Hyper (`5`) |
| :---: | :---: | :---: | :---: |
| ![PIP Sleepy mood](./assets/pip-sleepy.png) | ![PIP Grumpy mood](./assets/pip-grumpy.png) | ![PIP Shy mood](./assets/pip-shy.png) | <img src="./assets/pip-mobile.png" alt="PIP Hyper mood on mobile viewport" width="180" /> |

*(Note: Grumpy, Shy, and Mobile screenshots were captured just prior to a small forward adjustment of the eye catchlight direction; Cheeky and Sleepy reflect the latest version of [index.html](./index.html).)*

## Quick Start

Open [index.html](./index.html) directly in a modern browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. An internet connection is only needed to load `three.min.js` (r128) from `cdnjs.cloudflare.com`.

## Technical Details

- **SDF & Surface Nets mesh:** Single closed, indexed mesh built from smooth-minimum (`smin`) blended ellipsoids and capsules (`STEP = 0.022`) forming a plump daruma-moth silhouette that stands flat on the floor.
- **Quilt diamond padding:** Diagonal seam grid (`S = 0.45`) with seam-snapped vertices, outward cushion displacement (`PUFF_MAX = 0.1`), and vertex-color fold ambient occlusion.
- **Procedural `2048 × 2048` textures:**
  - 8 cloth patterns (`plain`, `flowers`, `polka`, `grid`, `stripes`, `corduroy`, `crosses`, `gingham`) assigned so adjacent diamonds never repeat the same cloth or color.
  - Heirloom palette: terracotta `#B8533E` (main, eyelids), sage `#6E8A72`, ochre `#CFA046`, unbleached cream `#E4D9C2`, linen thread `#EFE6D4`, espresso nose `#36231D`, and felt tooth `#ECE2CC`.
  - Matching bump canvas with seam gather folds, corduroy ribs, and a repeating weave tile (`bumpScale: 0.02` on `MeshPhysicalMaterial`).
- **Instanced plush details:** Linen stitches beside every seam (stretched spheres `0.055 × 0.016`), `5,000` tapered fluff cones forming the chest ruff and inner-ear tufts, and a spring-driven woven `PIP` cloth tag sewn into the side.
- **Studio lighting & color:** Glowing softbox panels converted via `THREE.PMREMGenerator`, one warm key light with soft shadows, `THREE.sRGBEncoding`, `THREE.NoToneMapping`, and `convertSRGBToLinear()` on material colors.
- **Responsive camera:** `24°` FOV camera whose distance adapts to the viewport aspect ratio so the full silhouette and jump headroom stay framed on both phones and ultrawides.

## Files

- [index.html](./index.html) — Self-contained 3D mascot page (1,320 lines).
- [PROMPT.md](./PROMPT.md) — Exact prompt pattern transcribed from `Living_3D_Patchwork_Mascot_Prompt.pdf` (`@dhakrey.ai`).
- [assets/](./assets/) — Preview screenshots (`pip-cheeky.png`, `pip-sleepy.png`, `pip-grumpy.png`, `pip-shy.png`, `pip-mobile.png`).
