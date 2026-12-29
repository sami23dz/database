# Movement & Traversal

## Design status

**CONFIRMED direction:** The game uses an RPG-style movement system rather than relying on the plain default Roblox character movement presentation.

The following player movement capabilities are planned:
- Walking.
- Running at a standard pace without stamina consumption.
- Sprinting at a higher pace; sprinting consumes stamina.
- Jumping.
- Crouching.
- Dash/dodge movement.

### Stamina

**CONFIRMED**
- Sprinting consumes stamina.
- Dodging and attacks do not consume stamina.

**TBD**
- Stamina capacity and sprint drain rate.
- Stamina regeneration rate and conditions.
- Whether stamina is used by any other actions (blocking remains a separate unresolved combat detail).
- Whether sprinting is interrupted by combat, damage or other movement states.

Do not assign stamina costs to dodge or attacks.

### Sprinting during combat

**CONFIRMED:** Sprinting remains available during combat; entering combat does not automatically disable it.

**PROPOSAL — sprint attack:** After sprinting, pressing the attack button may trigger a heavy forward-driving attack (a lunge-style attack) that knocks the enemy backward. This is not yet a fully specified or approved combat mechanic. Its activation window, animation, range, hit behaviour, counterplay and interaction with other combat states remain TBD.

The game will use custom character animations rather than the plain default Roblox animation set. Animation quality and consistency are part of the intended game feel.

**TBD:** Exact movement speeds, acceleration, sprint restrictions, dash distance/cooldown, dodge invulnerability rules (if any), crouch use cases, jump behaviour, air control, slopes, swimming, fall handling and movement-state transitions.

## Traversal

### Horses

**CONFIRMED direction:** Horses are a rideable traversal system. Players can ride horses to travel across the map more easily.

**TBD:** Horse availability and ownership, mounting/dismounting, controls, speed, stamina, terrain handling, combat while mounted, horse health, persistence, customisation and whether horses can be obtained, rented or summoned.

## Animation requirements

- Core movement states require custom animations.
- Movement animations should transition coherently rather than snapping between unrelated states.
- Combat and mounted animations should be designed as related but distinct animation sets.
- Exact animation list, rig requirements, blending rules and production pipeline remain TBD.

## Open questions

Movement tuning and traversal rules must be defined before implementation. Do not invent numeric values or special movement abilities without approval.
