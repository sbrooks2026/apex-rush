# 🏎️ Apex Rush — 3D Circuit Racing

A complete 3D arcade racing game in a **single HTML file**, built with [Three.js](https://threejs.org).
Race 3 laps against 4 AI rivals on a full grand-prix circuit with drift physics, lap timing, a minimap, and synthesized engine audio.

## Run it

Just open `index.html` in any modern browser (Chrome, Safari, Firefox, Edge).
Three.js loads from a CDN, so the first launch needs an internet connection.

If your browser blocks it when opened directly from disk, serve it locally instead:

```sh
python3 -m http.server 8347
# then visit http://localhost:8347
```

## Controls

| Key | Action |
|---|---|
| `W` / `↑` | Accelerate |
| `S` / `↓` | Brake / Reverse |
| `A` `D` / `←` `→` | Steer |
| `Space` | Handbrake — hold while turning to drift |
| `R` | Reset back onto the track |
| `P` / `Esc` | Pause |
| `M` | Mute |

## Gameplay

- **3 laps, 5 cars.** You start last on the grid — work your way to P1.
- **Stay on the asphalt.** Grass roughly halves your grip and top speed.
- Your car is the fastest on the straights; the AI brakes earlier into corners — outbrake them.
- Rivals rubber-band slightly, so the race stays close but is always winnable.
- Best lap time is saved in `localStorage` across sessions.

## Tuning

All the fun knobs live in the `CFG` object near the top of the script in `index.html`
(top speed, grip, drift grip, AI count/track shape via `controlPoints`, lap count, etc.).
A debug handle is exposed as `window.__game` in the console (`__game.fps`, `__game.freeCam = true` for a detached camera, etc.).
