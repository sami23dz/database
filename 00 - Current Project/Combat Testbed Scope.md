# Combat Testbed — Current Project Scope

**Status:** CONFIRMED PROJECT DIRECTION  
**Project type:** Small standalone Roblox multiplayer combat test game  
**Purpose:** Develop, test and validate the combat experience with real players before returning to the larger Untitled Knight RPG.

## 1. Why this project exists

The original RPG concept is too large for a first Roblox game. This testbed isolates the most important and technically demanding part: player-versus-player combat.

This is not the first release of the RPG, a vertical slice of its world, or a commitment to preserve every RPG feature. It is a focused development and learning project. Combat systems that prove successful may later be adapted for the RPG; they are not automatically guaranteed to transfer unchanged.

## 2. Current scope

**The game is about combat, and nothing else is required to make it a complete test session.**

- Players can enter a simple arena and fight one another.
- The environment can use a plain Roblox Baseplate / flat test space.
- The first weapon is the sword.
- The main work is combat feel, inputs, movement in combat, defence, hit detection, animation, networking, feedback and balance.
- Friends and other real players are the primary way to test whether the system is understandable, fair and enjoyable.
- Temporary test interfaces or basic match/session handling may be added only when needed to run combat tests.

## 3. Explicitly out of scope

Do not build these as part of the testbed unless the project owner explicitly brings them back into scope:

- Open world, kingdoms, villages or exploration.
- RPG progression, character levels, life paths, fame, morality or economy.
- Aura and supernatural progression.
- NPC societies, quests, missions, contracts or dialogue.
- Horses, traversal content, equipment collection or large inventories.
- Lore, story campaigns or large-scale world content.
- Custom environments and elaborate world art.

The old RPG documents remain in the repository as archived design history and future reference. They are not active requirements for this testbed.

## 4. Combat design direction

**Confirmed direction**
- Combat should reward player skill rather than repetitive button or cooldown spam.
- The sword is the initial weapon.
- Basic M1 attacks form the foundation of ordinary sword fighting.
- Additional techniques are intended to be learned through training, rather than replacing basic swordplay.
- The combat should feel grounded and readable. Avoid defaulting to exaggerated air-combo conventions or generic ranged attack spam.
- Combat must be tested with actual players, not judged only by how it reads in a design document.

**Not yet specified**
- Exact M1 combo structure, timing, recovery and interruption rules.
- The final set of learned techniques and how each is executed.
- Block, parry, dodge and other defensive interactions.
- Hit detection and server-authoritative combat rules.
- Movement and camera behaviour during combat.
- Damage, stun, posture, knockback and other combat values.
- Match format, spawn rules and round structure.

Do not invent these details and label them confirmed. Define and approve them in the relevant system documents before implementation.

## 5. Development principles

1. Build one complete combat interaction at a time.
2. Keep the environment deliberately simple so it does not distract from combat testing.
3. Prioritise responsiveness, readability, fairness and exploit resistance.
4. Test with multiple real players early; solo testing is insufficient for multiplayer combat.
5. Record observed problems and adjust the design based on evidence.
6. Avoid polishing unrelated systems or creating content that does not improve combat testing.
7. Do not return to RPG production until the owner is satisfied with the combat foundation.

## 6. Success criteria

The testbed is successful when players can understand and use the combat system, fights reward decisions and execution rather than spam, attacks and defences behave consistently under multiplayer conditions, and repeated sessions with real players reveal no unresolved foundational problems that block further development.

The owner decides when the combat foundation is satisfactory. No arbitrary percentage or feature count defines completion.
