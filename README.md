# Magnet Fighter

A dependency-free 2D arena combat game built with HTML5 Canvas and vanilla JavaScript. The game runs at a logical resolution of 960 x 540 and scales to fit the browser window.

## Run

Open `index.html` in a modern browser, or serve this folder with any static file server. No build step or package installation is required. Audio starts after the first click or key interaction, as required by browser autoplay policies.

## Controls

| Input | Action |
| --- | --- |
| WASD / Arrow keys | Move |
| Mouse | Aim |
| Hold left mouse | Pull metal and magnetic enemies into orbit |
| Release left mouse | Launch captured objects |
| Right mouse | Launch captured objects |
| E / Shift | Omnidirectional polarity pulse |
| Space | Shock-palm melee attack |
| Esc | Pause / resume |
| L (from menu or results) | Open operation select |

Hold the mouse field on a heavy anchor to grapple toward it. Destroy enemies to build combos and collect upgrade drops. Metal slugs can be caught by aiming the pull field at them.

## Campaign

The campaign includes ten JSON-style level definitions in `script.js`: Scrapyard Foundry, The Smelting Floor, Security Checkpoint, High-Voltage Substation, Scrap Colossus, Mag-Lev Freight Train, Stone Quarry Outpost, Jammer Relay Tower, Reactor Core Gauntlet, and The Polarity Sovereign. Each level defines its waves, magnetic objects, and hazards. Completing an operation unlocks the next one.

Unlocked operations, high scores, combo records, and upgrade selections are saved in browser `localStorage` under `magnet-fighter-progress`.

## Project files

- `index.html` — Canvas shell and script/style references.
- `style.css` — Responsive industrial-cyber arena presentation.
- `script.js` — Game loop, physics, enemies, hazards, campaign data, UI, and synthesized audio.
- `tests/smoke-test.js` — Dependency-free Node.js smoke test for startup, level selection, rendering, and controls.

Run the smoke test with:

```sh
node tests/smoke-test.js
```

## Implementation phase commits

These are retrospective phase records for functionality already present in the game code. Each commit records one phase; they do not represent a reconstruction of the original implementation chronology.

- Phase 01: Creating the Canvas game shell and state loop
- Phase 02: Adding player movement and mouse aiming
- Phase 03: Visualizing magnetic polarity and range
- Phase 04: Building reusable physics objects
- Phase 05: Implementing magnetic pull
- Phase 06: Adding orbit capture
- Phase 07: Launching captured objects
- Phase 08: Adding heavy-anchor grapple movement
- Phase 09: Implementing object collision physics
- Phase 10: Rendering magnetic tethers and field rings
- Phase 11: Adding the shock-palm melee attack
- Phase 12: Creating the base enemy behavior
- Phase 13: Adding Scrap Drone enemies
- Phase 14: Calculating kinetic impact damage
- Phase 15: Adding Riot Shield Bot enemies
- Phase 16: Adding Tesla Coil hazards
- Phase 17: Adding crusher and spike hazards
- Phase 18: Adding explosive magnetic barrels
- Phase 19: Adding magnetic energy management
- Phase 20: Adding hit-stop, screen shake, and impact sparks
- Phase 21: Adding magnetic-immune Stone Golems
- Phase 22: Implementing the polarity pulse wave
- Phase 23: Adding projectile deflection
- Phase 24: Adding Railgun Sniper enemies
- Phase 25: Adding combo multipliers and style ranks
- Phase 26: Adding Charged EMP Batteries
- Phase 27: Adding Polarity Leech jammers
- Phase 28: Adding between-wave player upgrades
- Phase 29: Synthesizing game audio with Web Audio
- Phase 30: Building JSON-driven levels and wave spawning
- Phase 31: Creating Level 1: Scrapyard Foundry
- Phase 32: Creating Level 2: The Smelting Floor
- Phase 33: Creating Level 3: Security Checkpoint
- Phase 34: Creating Level 4: High-Voltage Substation
- Phase 35: Creating Level 5: Scrap Colossus boss fight
- Phase 36: Creating Level 6: Mag-Lev Freight Train
- Phase 37: Creating Level 7: Stone Quarry Outpost
- Phase 38: Creating Level 8: Jammer Relay Tower
- Phase 39: Creating Level 9: Reactor Core Gauntlet
- Phase 40: Creating Level 10: Polarity Sovereign boss fight
- Phase 41: Adding boss bars and telegraphed attacks
- Phase 42: Adding level selection and score tracking
- Phase 43: Persisting campaign progress and upgrades
- Phase 44: Adding the Level 1 interactive tutorial
- Phase 45: Balancing difficulty across the campaign
- Phase 46: Building the industrial combat HUD
- Phase 47: Polishing menus, pause, results, and retry flows
- Phase 48: Adding floor distortion, trails, and combat popups
- Phase 49: Optimizing collisions and particle handling
- Phase 50: Integrating and validating the complete game
