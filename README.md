# APEX HIGHWAY

A high-end HTML5 time-attack racer that runs in the browser on phones. Single self-contained `index.html` plus one local 3D model — no build step.

## Features

- **Real Ferrari 3D model** (`ferrari.glb`, 51 parts) as the player car, with animated steering and spinning wheels, working brake lights, and clearcoat PBR paint lit by the environment
- **Closed-loop 2.4 km circuit** with curves, elevation changes and corner banking
- **Real captured HDRI skies** (Poly Haven, CC0) for image-based lighting and reflections, with day and golden-hour presets
- **Real PBR textures** for asphalt (diffuse, normal, roughness) and terrain
- **Analog steering pad** for touch (drag left/right) plus analog keyboard steering
- Track-space handling: speed-sensitive steering, outward corner drift, throttle oversteer, off-road rumble, guardrail collisions, body roll and pitch
- **Traffic AI** cars that slow for corners and can be overtaken or contacted
- **Checkpoint time attack**: 45 s on the clock, +12 s per sector, +20 s per lap; lap timing and persisted best lap
- **Four cameras**: chase, hood, bumper, cinematic trackside (button or `C`)
- Subtle bloom post-processing, instanced and color-varied scenery, procedural engine and wind audio
- Phone-friendly: capped pixel ratio, fog-based draw distance, safe-area layout, graceful fallbacks if assets fail to load

## Run

Serve this folder with any static file server and open `index.html`, for example:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`. An internet connection is required for Three.js, the Draco decoder, fonts, HDRI skies and textures (jsdelivr and Poly Haven CDNs); `ferrari.glb` is served locally. A modern browser with import-map support is needed (Chrome 89+, Safari 16.4+).

## Controls

| Action | Touch | Keyboard |
| --- | --- | --- |
| Steer (analog) | Drag the steering pad | A / D or ← / → |
| Accelerate | GAS | W or ↑ |
| Brake | BRAKE | S or ↓ |
| Cycle camera | 📷 button | C |
| Day / golden hour | ☀ button | V |
| Pause | Ⅱ button | — |

Best experienced in landscape with sound on.

## Credits

- HDRI skies and PBR textures: [Poly Haven](https://polyhaven.com) (CC0)
- Ferrari model: [three.js examples](https://github.com/mrdoob/three.js/tree/r160/examples/models/gltf) (mrdoob/three.js)
- 3D engine: [Three.js](https://threejs.org) (MIT)

## Verification

- Module JavaScript passes `node --check`; all DOM ids referenced by the script are present
- All CDN module and Draco decoder URLs verified reachable (HTTP 200)
- Headless Chromium verified the Draco-compressed Ferrari loads with 51 meshes and four wheel rigs, and rendered both menu and gameplay without JavaScript errors
- Browser interaction checks passed for analog steering and cancellation, focus/pause input resets, wheel animation, brake lights, checkpoint/lap bonuses, TIME UP and restart
- Track layout analyzed numerically: no self-intersections, minimum corner radius 57 m, maximum grade 5%
- Road ribbon geometry validated: all face normals point upward, no invalid indices
- Handling simulated with an autopilot: full lap in 73.8 s, max lateral deviation 0.46 m, no rail contact; parameter sweep confirmed controllability
- Wheel rig tested on the real model hierarchy and a synthetic replica: zero drift when reparenting pivots, spin rotates around the axle in the correct forward-roll direction, steering rotates around the vertical axis
