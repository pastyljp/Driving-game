# APEX HIGHWAY

A high-end HTML5 time-attack racer that runs in the browser on phones. Single self-contained `index.html` — no build step.

## Features

- **Closed-loop 2.4 km circuit** with curves, elevation changes and corner banking (procedurally generated, validated drivable)
- **Real captured environment lighting**: CC0 HDRI skies from [Poly Haven](https://polyhaven.com) drive image-based lighting and reflections; day and golden-hour presets
- **Real PBR textures** for asphalt and terrain (diffuse, normal, roughness maps)
- Track-space vehicle physics: speed-sensitive steering, corner drift, off-road rumble, guardrail collisions, body roll and pitch
- **Traffic AI** cars that slow for corners and can be contacted/overtaken
- **Time trial**: lap timing, sector splits, best-lap persistence
- **Four cameras**: chase, hood, bumper, cinematic trackside (button or `C`)
- Day/golden-hour toggle (button or `V`), subtle bloom post-processing
- Touch controls plus keyboard, HUD with speed/gear/RPM/lap time, procedural engine and wind audio
- Phone-friendly: capped pixel ratio, instanced scenery, fog-based draw distance, safe-area layout, graceful fallbacks if assets fail to load

## Run

Serve this folder with any static file server and open `index.html`, for example:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`. An internet connection is required: Three.js, fonts, HDRI skies and textures load from CDNs (jsdelivr and Poly Haven). A modern browser with import-map support is needed (Chrome 89+, Safari 16.4+).

## Controls

| Action | Touch | Keyboard |
| --- | --- | --- |
| Steer | ◀ ▶ buttons | A / D or ← / → |
| Accelerate | GAS | W or ↑ |
| Brake | BRAKE | S or ↓ |
| Cycle camera | 📷 button | C |
| Day / golden hour | ☀ button | V |
| Pause | Ⅱ button | — |

Best experienced in landscape with sound on.

## Credits

- HDRI skies and PBR textures: [Poly Haven](https://polyhaven.com) (CC0)
- 3D engine: [Three.js](https://threejs.org) (MIT)

## Verification

- Module JavaScript passes `node --check`
- Track layout analyzed numerically: 2.36 km, no self-intersections, minimum corner radius 57 m, maximum grade 5%
- Road ribbon geometry validated: all face normals point upward, no invalid indices
- Track-space physics simulated: outward corner drift verified; an autopilot completed a full lap in 73.8 s staying within 0.66 m of the centerline
- All CDN asset URLs verified reachable with CORS enabled
