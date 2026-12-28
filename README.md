# Ganja City 3D

A single-file, browser-based 3D open-world driving and free-roam sandbox set in **Ganja, Azerbaijan** (`40.68° N, 46.38° E`), centered around **Şah İsmayıl Xətai prospekti** and **Azərbaycan Texnologiya Universiteti (ATU)**.

Built with **Babylon.js 9.40.0**, optional **Havok v2** WebAssembly physics, custom GLSL shaders, and embedded 3D assets — running directly in a single self-contained HTML file with no build step or external 3D asset server required.

**Made by Eldar**

---

## Features

### Real-World Ganja Map & Procedural City
- **OpenStreetMap layout**: Roads, buildings, and neighborhoods derived from real Ganja OSM data, plus a landmark **ATU** entrance featuring an aglay-stone facade, shabaka window panel, plaza, and gold signage.
- **Chunk-streamed modular architecture**: Buildings generated deterministically from a fixed random seed using `InstancedMesh` / thin instances (walls, ledges, pillars, balconies, fire escapes, shop fronts, awnings, signs, AC units, roof tanks, street bins, overhead cables, and setback towers).
- **Road-aware street dressing**: Spatial road-grid clearance keeps trees and lamps off the asphalt, paired with animated traffic lights.
- **Interactive vector minimap & full map**: Cached 2D OSM vector minimap and full-screen map overlay with live player, vehicle, and traffic markers.

### Vehicles, Character & Physics
- **Playable Lada 2107 (VAZ-2107)**: Embedded GLB-converted sedan with classic automotive enamel PBR paint, dark smoked glass, warm halogen headlights, realistic ruby taillights (brightening on brake), rotating steering wheel synced to steering angle, and interior cabin. Available in multiple finishes (*Sapphire Blue, Emerald Green, Ivory White, Burnt Orange, Champagne Gold*).
- **Playable Trevor character**: Embedded 3D model with 7 textures and custom re-boned joint pivots (hip, knee, shoulder, elbow, neck) plus an A-pose shoulder drop so idle, walk, sprint, jump, door entry/exit, and seated driving animations fit his proportions.
- **120 Hz Dynamic Bicycle + Pacejka physics**: Fixed-substep car simulation with longitudinal weight transfer, RWD friction-circle grip loss, handbrake drift, tire-slip indicator (`SLIP`), SVG tachometer, and synthesized Web Audio SFX (engine/screech, door open/close, footsteps, jump/land).
- **Havok v2 physics with hybrid fallback**: Loads Babylon's `HavokPhysics_umd.js` WASM plugin asynchronously with ground and vehicle proxy colliders (`PhysicsAggregate`), paired with direct car-vs-car and car-vs-NPC impulse collisions so gameplay works smoothly even offline or inside restricted WebViews.
- **Alive streets**: Neighborhood-recycled AI driving traffic cars and walking sidewalk NPCs that react to red lights and the player.

### Rendering & Atmosphere
- **PBR materials with interior mapping**: Brick with mortar, stained concrete, faux-3D room interiors behind windows, grained asphalt with cracks/patches/manholes/worn lane paint, and matte rubber tires.
- **Half-resolution planar wet-road reflections**: `MirrorTexture` rendered from a mirrored camera below the road into a custom GLSL shader featuring sharp puddles, stretched/blurred wet asphalt reflections, Fresnel falloff, darkened wet asphalt, and animated raindrop ripple rings.
- **Night-lit city**: Default night mode with emissive signs, shop windows, ~1/3 of flat windows, street lamps, headlights, and taillights. A dynamic closest-lights pool lights surrounding roads and facades while keeping draw cost bounded.
- **Half-resolution volumetric air lighting & lit rain streaks**: Depth-based raymarching (`16–24` steps) with interleaved gradient noise jitter, thin noisy height fog, near-camera clear zone, downward lamp cones, tinted sign halos, and forward headlight beams. 3D rain streaks wrap around the camera and flash when passing through those lights.
- **Dynamic hybrid shadows**: Tightened high-quality PCF directional shadows cast by buildings, all cars, and the player, blended with feathered unlit underbody ambient occlusion shadows (`cs_...`) and a ground contact disc under the character.
- **Film finish pass**: Final post-process featuring camera-velocity motion blur (plus a **Multi-Sample** recording toggle in the menu) with a sharp player-car mask so the car stays crisp while the street blurs, filmic S-curve tone mapping, cool shadows / warm highlights split toning, thin horizontal anamorphic streaks, light vignette, and fine animated 35mm grain.

### Controls & Interface
- **Desktop & mobile ready**: Responsive HUD with editorial serif title screen, centered gameplay crosshair, touch joystick + action buttons on foot, and dedicated steer/gas/brake/drift/exit touch controls when driving.

| Action | Key / Control |
| --- | --- |
| Move / Drive | `WASD` or Arrow Keys |
| Enter / Exit VAZ-2107 | `F` (or **Car** / **Exit** button) |
| Jump / Handbrake Drift | `Space` (or **Jump** / **Drift** button) |
| Cycle Time of Day | `T` (or **Menu → Time**) |
| Toggle Rain & Wet Roads | `V` (or **Menu → Weather**) |
| Open / Close Full Map | `Tab` (or **Map** button) |
| Recording Motion Blur | **Menu → Film Blur** (`Velocity` / `Multi-Sample`) |

---

## Getting Started

1. Clone or download the repository containing `Ganja_City_v3.html`.
2. Open `Ganja_City_v3.html` directly in a modern WebGL-capable browser (desktop or mobile), or serve it locally:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000/Ganja_City_v3.html`.
3. Click **Play** to enter Ganja (or **Open Map** to inspect the OSM layout).

> **Note:** An internet connection is only used on first load to fetch `babylon.js` (`9.40.0` from cdnjs with jsDelivr fallback) and the optional `HavokPhysics_umd.js` WASM module. All city data, shaders, textures, audio synthesis, and 3D models are embedded inside the HTML file.

---

## Menu & Extra Map Loading
Open **Menu** in the top-right corner to access:
- **Atmosphere**: Time of day (*Midday, Golden Hour, Sunset, Night*), Weather (*Dry Asphalt / Rain (Wet)*), Film Blur (*Velocity / Multi-Sample*), and Sound toggle.
- **World**: Return to ATU spawn and Walk Animation test toggle.
- **Map Data**: Load custom `.geojson` / `.json` city files, OSM extras, or fetch additional Ganja data via Overpass.
- **Physics Engine**: Live status showing whether **Havok v2 Active** or **Hybrid Solver (Fallback)** is running.

---

## Tech Stack
- **Rendering**: [Babylon.js](https://www.google.com/search?q=https%3A%2F%2Fwww.babylonjs.com%2F) `9.40.0` + Custom GLSL (wet-road planar reflection, volumetric raymarch, lit rain streaks, film finish)
- **Physics**: Havok v2 (`HavokPhysics_umd.js` / `BABYLON.HavokPlugin`) + custom 120 Hz Pacejka Dynamic Bicycle vehicle solver
- **Audio**: Procedural Web Audio API synthesizer
- **Map Data**: OpenStreetMap (Ganja, Azerbaijan)

---

## Credits
**Made by Eldar**
