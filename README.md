# Elemental Cars — Open World 3D

A GTA-inspired open-world 3D game with driving, on-foot exploration, and elemental powers. Built with Three.js (WebGL) — single HTML file, no build step.

## Play

Open `index.html` in any modern browser with WebGL support (Chrome, Firefox, Edge).

## Features

- **Open-world city** — procedurally generated grid city with roads, buildings, and windows
- **Drive or walk** — enter/exit your car with `G`, explore on foot
- **Day/night cycle** — dynamic lighting, sky colors, building lights at night
- **3 camera modes** — chase, cinematic, hood (`C` to toggle while driving)
- **Minimap** — real-time city map with your position
- **Building collisions** — crash into buildings
- **5D driving** — accelerate, steer, ascend/descend, boost, drift
- **5 elemental powers** — fire, water, earth, air, lightning

## Controls

### Driving
| Control | Action |
|---------|--------|
| `W` / `S` | Accelerate / brake |
| `A` / `D` | Steer |
| `Q` / `E` | Ascend / descend |
| `Shift` | Boost |
| `Space` | Toggle drift |
| `C` | Cycle camera mode |
| `G` | Exit vehicle (must be slow) |

### On Foot
| Control | Action |
|---------|--------|
| `W` `A` `S` `D` | Walk |
| `Shift` | Run |
| `G` | Enter vehicle (must be near) |

### Elements (while driving)
| Key | Action |
|-----|--------|
| `1`–`5` | Attune to element |
| `F` | Unleash elemental power |

## Elemental Powers

| Key | Element | Effect |
|-----|---------|--------|
| `1` | 🔥 Fire | Speed burst + flame particles |
| `2` | 💧 Water | Restores boost meter |
| `3` | 🪨 Earth | Slams car to ground |
| `4` | 💨 Air | Gain altitude + max speed |
| `5` | ⚡ Lightning | Overcharge speed |

## Tech

- Three.js r128 via CDN
- WebGL renderer with shadows
- Custom sky shader with day/night cycle
- Procedural city generation
- 3D particle system
- Canvas-based minimap
- Simple humanoid character model with walk animation
