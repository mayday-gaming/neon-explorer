<div align="center">

<img src="docs/cover.jpg" alt="A white interceptor among the stars, with the radar and the flight manual on the HUD" width="860">

# Neon Explorer 3D

**Fly a neon-lit interceptor through a procedurally generated solar system.**

![Not online yet: run it locally](https://img.shields.io/badge/not_online_yet-run_it_locally-00b3c7?style=for-the-badge)

![version: 0.1.0](https://img.shields.io/badge/version-0.1.0-3f8f88) ![platform: desktop](https://img.shields.io/badge/platform-desktop-555) [![licence: MIT](https://img.shields.io/badge/licence-MIT-34476e)](LICENSE)

</div>

A browser 3D space shooter: fly, fight alien threats and push your engines to warp.

## Features

- **Quaternion-based flight**: smooth pitch, yaw, roll and barrel rolls
- **Combat**: laser weapons with projectile physics and hit detection against alien ships
- **Tactical HUD**: radar sweep, planet markers, alien threat indicators, speed readout
- **Two cameras**: third-person chase cam and first-person cockpit
- **Post-processing**: ACES filmic tone mapping and Unreal bloom
- **Procedural space**: a 20,000-star skybox, 7 planets with generated textures, a 1,500-asteroid belt and 15 alien fighters
- Synthesised engine noise and laser sounds, inertia, collision bounce and shield flash

## Controls

| Action | Key |
| --- | --- |
| Thrust forward / backward | `W` / `S` |
| Yaw left / right | `A` / `D` |
| Pitch up / down | `↑` / `↓` |
| Barrel roll | `Q` / `E` |
| Quantum boost | `Shift` |
| Warp jump | `Space` |
| Cruise control | `C` |
| Auto-level | `X` |
| Fire laser | Left mouse / `L` |
| Toggle camera | `V` |
| Toggle the controls panel | `I` |

## Run it locally

You need Node 18 or later.

```bash
npm install
npm run dev       # http://localhost:5173
npm run build && npm run preview
```

## Built with

- [three.js](https://threejs.org) and [Vite](https://vitejs.dev)
- Web Audio for the engine and lasers

## Project layout

```
index.html          entry point and HUD markup
src/main.js         scene setup, render loop, camera logic
src/player.js       ship physics, weapons, input, audio
src/environment.js  starfield, planets, asteroids, aliens
src/hud.js          tactical markers and planet info
src/style.css       HUD and UI styles
```

## Changelog and authors

- What changed in each version: [CHANGELOG.md](CHANGELOG.md)
- Who made what, and the work by others it uses: [AUTHORS.md](AUTHORS.md)

## Licence

Released under the MIT licence: see [LICENSE](LICENSE).

---

<div align="center">

<sub>Part of <a href="https://mayday-gaming.github.io/"><b>Mayday Gaming</b></a>, hand-made games that run in the browser · made by <a href="https://github.com/its-me-mayday">Luca Maggio</a></sub>

</div>
