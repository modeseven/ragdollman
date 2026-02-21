# Ragdoll Man

Single-file browser game (`index.html`) — ragdoll stick figures with Euphoria-style active physics.

## Tech Stack
- **Matter.js** v0.20.0 via CDN — 2D physics engine (bodies, constraints, collisions)
- **Canvas 2D** — custom stick-figure rendering (no Matter.js renderer)
- **Web Audio API** — synthesized sound effects (no external audio files)
- No build tools, no dependencies beyond the CDN script

## Architecture

Everything lives in `index.html`. Key sections in order:

1. **Sound system** — `ensureAudio()`, `playHit()`, `playFuseBeep()`, `playExplosion()` using oscillators + noise buffers
2. **Canvas/walls** — fullscreen canvas, dynamic wall repositioning on resize
3. **Type system** — `RAGDOLL_TYPES` config (normal, burster) with scale, hp, forces, label
4. **Ragdoll factory** — `createRagdoll(x, y, colorIndex, typeName)` builds 10 body parts, 9 joint constraints, 6 angular limits. Uses `Body.nextGroup(true)` for self-collision prevention. All dimensions scale by `type.scale`.
5. **Explosion/damage** — `explodeRagdoll()` removes constraints and scatters parts. `burstExplode()` adds AoE blast. `damageRagdoll()` handles HP and stun logic.
6. **Spawning** — `spawnOne(x, y, typeName)`, `spawnInitial()`, `removeAllRagdolls()`
7. **Mouse interaction** — `MouseConstraint` for grab/drag, `findOwner(body)` maps physics bodies to ragdoll objects
8. **Collision handling** — ragdoll-vs-ragdoll stuns, ragdoll-vs-environment damage
9. **Euphoria AI** (`beforeUpdate` event) — per-ragdoll active physics: torso uprighting, head stabilization, charging/running, normal balancing, airborne flailing, grabbed struggling, burster fuse countdown
10. **Rendering** — `drawRagdoll()` with color interpolation, X eyes, HP hearts, status text, burster fuse glow
11. **Key bindings** — Space=spawn normal, B=spawn burster, R=reset

## Adding New Ragdoll Types

1. Add entry to `RAGDOLL_TYPES` with `scale`, `hp`, `chargeForce`, `liftForce`, `label`
2. Add type-specific AI behavior in the `beforeUpdate` handler (check `r.typeName`)
3. Add type-specific rendering in `drawRagdoll()` if needed
4. Add keybinding in the `keydown` listener, update HUD text

## Key Patterns
- Ragdoll objects carry all state: `typeName`, `type`, `scale`, `hp`, `dead`, `stunTimer`, `isGrabbed`, `fuse`, `chargeDelay`
- `steerAngle(body, targetAngle, strength)` is the core helper for active ragdoll behavior
- Function declarations are hoisted — order in the file doesn't affect call availability
- Colors cycle via `colorIndex % COLORS.length`

## Running
Open `index.html` in a browser. No server required (all assets via CDN).
