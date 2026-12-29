# UI & UX Direction

This document records experience requirements implied by the current design. It does not define a finished interface.

## Camera

**Status: CONFIRMED**

- The game uses a third-person camera positioned behind the player character.
- The player can freely rotate the camera during normal exploration and combat.
- The game does not automatically lock the camera onto enemies.
- Players may optionally use Roblox Shift Lock. When enabled, the camera follows the standard Roblox Shift Lock behavior and aligns the character's facing direction with the camera.

The exact camera distance, zoom limits, sensitivity, collision behavior and mobile-specific camera tuning remain TBD.

## Combat controls and settings

**CONFIRMED**
- The sprint heavy attack uses the normal heavy-attack button by default while sprinting.
- A setting lets players switch to a separate dedicated sprint-attack button.

**TBD:** Exact mobile button placement, control presentation and equivalent desktop/controller mappings.

## Required player-facing information and interactions

The game will eventually need ways for players to:
- Identify and interact with NPCs.
- Understand available missions, contracts and royal orders.
- See their current affiliation and status.
- Track fame and morality.
- Understand aura and its separate properties once awakened.
- Access travel options at docks.
- Understand important world events and participation opportunities.
- Manage character information and progression.

## Decisions still open

- HUD layout.
- Inventory and equipment interface.
- Quest log.
- Map and travel interface.
- Character sheet.
- Aura interface.
- Interaction prompts and dialogue presentation.
- Notification rules.
- Full mobile control layout.
- Accessibility and settings.

Mobile is the first target device. The interface should be designed and tested on a phone before assuming desktop layouts will translate well.
