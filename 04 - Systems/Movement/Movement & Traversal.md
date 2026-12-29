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
- When stamina reaches zero, sprinting stops immediately and the character switches back to normal running. There is no gradual slowdown.
- Stamina regeneration begins after a very brief delay once sprinting stops.
- Once the regeneration delay has passed, stamina regenerates during any state or activity in which the player is not sprinting. This includes walking, standing still, crouching and other non-sprinting actions.

**TBD**
- Exact duration of the regeneration delay.
- Stamina capacity and sprint drain rate.
- Stamina regeneration rate after the delay.
- Sprint interruption rules caused by damage or other movement states.

Do not assign stamina costs to dodge or attacks.

### Sprinting during combat

**CONFIRMED**
- Sprinting remains available during combat; entering combat does not automatically disable it.
- The sprint heavy attack uses the normal heavy-attack button by default. When the player is actively sprinting and presses that button, it automatically triggers the sprint-specific heavy attack.
- A Settings option allows players to separate this into a dedicated sprint-attack button instead of using the normal heavy-attack button.
- The sprint heavy attack only triggers while the player is actively sprinting at the moment the button is pressed; there is no post-sprint grace window.

**ATTACK CONCEPT:** The sprint heavy attack sends the enemy backward. A lunge-style movement/attack has been considered, but whether it is included is not confirmed.

**TBD:** The exact animation, range, hit behaviour, knockback strength, counterplay and interactions with other combat states. The separate-button setting's exact control layout also remains TBD.

The game will use custom character animations rather than the plain default Roblox animation set. Animation quality and consistency are part of the intended game feel.

**TBD:** Exact movement speeds, acceleration, dash distance/cooldown, dodge invulnerability rules (if any), crouch use cases, jump behaviour, air control, slopes, swimming, fall handling and movement-state transitions.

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
