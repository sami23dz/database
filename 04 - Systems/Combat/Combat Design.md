# Combat Design

## Combat philosophy

Combat should reward the player's own ability rather than relying on a conventional skill tree that unlocks a fixed list of attacks.

Weapons have different attack characteristics and patterns. Performance depends on how well players execute, combine and choose from the attacks available to them.

A player who understands the combat system should be able to defeat multiple weaker opponents and, with sufficient skill, challenge opponents with aura. Fighting aura users should remain considerably more difficult for a character without aura.

## Weapon identity

Different weapon categories should feel distinct through handling and available attacks.

The sword is the current example: it may support broad or vertical slashes and attacks from different angles. This is an illustration of weapon-specific variety, not a final move list.

**CONFIRMED**
- The first release and prototype use the sword only. Other weapons come later.
- Combat is designed mobile-first.
- Attacks are direction-based.
- Defensive actions are block, parry and dodge.
- Dodging and attacks do not consume stamina.
- Sprinting remains available during combat.
- Sprinting consumes stamina; when stamina reaches zero, the character immediately returns to normal running.
- By default, pressing the normal heavy-attack button while actively sprinting automatically triggers a sprint-specific heavy attack. It does not trigger after sprinting has already stopped.
- Players can change a setting to use a separate dedicated sprint-attack button instead.

**Sprint heavy attack concept:** The attack sends the enemy backward. A lunge-style movement/attack has been considered, but is not confirmed. Exact animation, range, hit behaviour, knockback strength and counterplay remain to be defined.

**PROPOSAL — not confirmed:** Hold the attack button and drag to choose left slash, right slash, overhead or thrust, reducing conflict with camera swipes. Blocking stops most frontal damage and drains stamina; parrying is a tap just before impact that staggers the attacker.

**TBD:** Weapon statistics, animation requirements, hit detection, recovery windows, heavy-attack rules and balancing.

## No traditional skill tree

- Weapons define the kinds of attacks they can perform.
- Players develop skill by learning and executing the combat system.
- Attributes and aura can improve performance but do not replace execution.
- Winning difficult encounters should depend on more than accumulated progression.

## Relationship between combat and aura

| Layer | Without aura | With aura |
|---|---|---|
| Weapon attacks | Ordinary weapon capabilities | Existing attacks can be enhanced and gain aura effects |
| Effective reach | Limited by weapon and ordinary attack design | Certain attacks can extend beyond physical reach |
| Physical capability | Ordinary physical development | Aura can enhance speed, strength and durability |
| Ranged effects | Ordinary weapon capabilities | Aura can create projected attacks or enhance projectiles |

Aura should amplify combat, not turn every weapon into the same generic magic tool.

## Balance principles

- Higher progression should provide meaningful advantages without making execution irrelevant.
- Aura should be powerful, but a non-aura player should not be automatically helpless in every encounter.
- The difference between new and veteran aura users should come from several properties, not one level number.
- Weapon identity should remain readable after aura is introduced.

## Downed state and defeat

**CONFIRMED**
- At 0 health, a player drops to the floor. Anyone can finish them.
- If nobody finishes them within 30 seconds, they get up with low health.
- A finished player respawns and loses some fame and money. A downed player who gets up loses neither.
- One defeat takes at most 5% of carried money and a small amount of fame.
- One player can take from the same victim only once a day.

**PROPOSAL:** Spars and training cost nothing; fame and money never go below zero.

## PvP rules

**CONFIRMED**
- PvP is allowed everywhere outside towns.
- Inside towns there is no open PvP, only duels.
- New players are protected until they reach a set fame level. Protection ends early if they attack someone.

**TBD:** New-player protection threshold and further rules for duels, abuse prevention and edge cases.

## Open combat questions

See [Open Decisions](../../01%20-%20Game%20Plan/Open%20Decisions.md) for unresolved stamina, posture, neutral-NPC, hit-detection and balancing questions.
