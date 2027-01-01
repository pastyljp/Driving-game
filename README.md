# APEX HIGHWAY

A high-end HTML5 driving game that runs in the browser on phones. Single self-contained `index.html` — no build step.

## Features

- 3D arcade racer rendered with Three.js (WebGL), ACES tone mapping, PBR clearcoat car paint and a procedural sky with sun reflections
- Procedurally modeled supercar with animated wheels, steering, body roll and brake lights
- Endless scrolling highway with lane markings, guardrails, trees, street lights, buildings, overhead signs and distant mountains
- Speed-sensitive steering, off-road rumble, guardrail collisions, speed-based FOV and camera shake
- Touch controls (steering buttons + gas/brake pedals) and keyboard support
- HUD with speed, gear, RPM bar, run time, distance and persisted top speed
- Procedural WebAudio engine and wind sound with mute toggle
- Phone-friendly: capped pixel ratio, instanced roadside objects, fog-based draw distance, safe-area aware layout

## Run

Serve this folder with any static file server and open `index.html`, for example:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000` (or your phone on the same network). An internet connection is required to load Three.js and the font from CDNs.

## Controls

| Action | Touch | Keyboard |
| --- | --- | --- |
| Steer | ◀ ▶ buttons | A / D or ← / → |
| Accelerate | GAS | W or ↑ |
| Brake | BRAKE | S or ↓ |
| Pause | Ⅱ button | — |

Best experienced in landscape with sound on.

## Verification

- Module JavaScript passes `node --check`
- All DOM ids referenced by the script are present in the HTML
