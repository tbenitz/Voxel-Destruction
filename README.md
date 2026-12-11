# VOXEL FOUNDRY 2.0

A self-contained browser-based voxel destruction and engineering sandbox. Open `index.html` in a modern browser; no packages, server, API key or network requests are required.

## Gameplay
Build machines from 17 structural and functional materials, deploy a preset or your own blueprint, and take on ten scenarios. Sandbox mode provides field cutting and blast tools; Engineering Challenge mode requires fitted machine equipment for those actions. Three difficulty settings adjust structural strength and cargo damage. Best clean-run times are stored locally per map, rule set and difficulty.

| Map | Goal |
| --- | --- |
| Bastion Breach | Demolition |
| Bridge Crossing | Cargo delivery over a destructible bridge |
| High-rise Failure | Structural collapse |
| Open Proving Ground | Free play |
| Quarry Run | Technical checkpoint course |
| Container Port | Demolition |
| Alpine Supply Route | Cargo delivery on low-grip terrain |
| Refinery Yard | Chain reactions |
| Desert Slalom | Timed checkpoint course |
| Rail Viaduct | Elevated structural collapse |

Ten blueprints: Field Ram, Cargo Hauler, Light Scout, Heavy Impact Rig, Iron Crawler, Quarry Bulldozer, Pulse Carrier, Dune Runner, Recovery Rig and Rocket Sled.

## Controls
| Key | Action |
| --- | --- |
| WASD / arrows | Drive and steer |
| Shift | Powered boost |
| Space | Pulse launcher |
| F | Rotary cutter (hold) |
| T | Attach/release winch |
| H | Repair surviving modules |
| G | Activate installed charge modules |
| B | Brake |
| R | Recover machine |
| Esc | Pause |
| Mouse drag / wheel | Orbit / zoom |

The workshop supports adding and removing blocks, mirror construction, undo, blueprint import/export and connected-chassis validation. Track, motor, battery, wedge, cutter, launcher, winch and armor modules affect machine behavior. Disconnected machine modules break away as debris.

## Run online
To publish the game, enable GitHub Pages for the root of the main branch in repository Settings → Pages. Alternatively, download index.html and open it directly.

## Technical notes
WebGL 2 instanced rendering with CPU canvas fallback; fixed-step gameplay physics, six-face support graph, fatigue, spatially hashed debris, synthesized impact sound and local records. This is a gameplay approximation, not an engineering analysis tool. The committed JavaScript was syntax checked and simulation tested in a mocked DOM: all maps and presets initialized, movement, checkpoint completion, ammunition, vehicle fracture and bridge collapse passed. Real-browser rendering and performance on individual devices still need testing.
