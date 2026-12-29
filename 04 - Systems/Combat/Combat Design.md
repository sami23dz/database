# Combat Design

**Status:** Active design document for the Combat Testbed.

## 1. Combat philosophy

Combat should be skillful, readable and grounded in the context of a stylised Roblox sword-fighting game. Winning should depend substantially on player decisions and execution, not simply on repeatedly pressing attack or rotating through cooldowns.

The testbed exists to discover whether this philosophy works in actual multiplayer play. Design assumptions must be validated with players.

## 2. Confirmed direction

- Sword is the initial and only weapon for the testbed.
- Basic M1 attacks are the foundation of ordinary sword combat.
- Additional techniques are intended to be learned through training.
- Basic swordplay must remain useful after techniques are unlocked; techniques must not make M1 irrelevant.
- Combat should emphasise timing, awareness, positioning, defence and choosing appropriate attacks.
- The intended feel is grounded and readable rather than built around exaggerated air-combo conventions.
- Repetitive ranged attacks and attacks that can be spammed without meaningful risk should not define the combat identity.
- Combat is developed and tested with real players in a simple flat environment.

## 3. Basic attacks and techniques

### Basic M1 attacks
M1 is the standard basic attack input. It is the foundation of sword fighting, not a disposable starter move.

**TBD**
- Number and structure of attacks in the basic chain.
- Whether repeated presses, timed presses or held input advance the chain.
- Input buffering, interruption, recovery and combo reset behaviour.
- Whether attacks vary by movement state, distance or context.
- How the attack chain can be defended against or punished.

### Learned techniques
Additional sword techniques are intended to be unlocked through training.

**Design requirement:** A learned technique should add a meaningful option or tactical decision, not simply become a stronger attack that replaces basic swordplay.

**TBD**
- Initial technique list.
- Training and unlock requirements.
- How techniques are activated and whether they use cooldowns, resources or other restrictions.
- Their attack properties, counterplay and balance.
- Whether techniques are available in a fixed loadout or selected before a fight.

## 4. Grounded combat direction

The combat should communicate physical actions clearly. Avoid treating launch attacks and extended air combos as default ways to create depth. Avoid generic ranged slash spam as a substitute for close-range swordsmanship.

This does not prohibit every stylised or supernatural mechanic in any future project; it defines the current testbed's direction. The testbed has no aura or supernatural combat system.

## 5. Defence and movement

Defensive and movement mechanics are part of combat, but their exact rules are not yet approved.

**TBD**
- Block behaviour and restrictions.
- Parry timing, success and failure outcomes.
- Dodge movement, invulnerability (if any), recovery and counterplay.
- Stamina or other resource use.
- Attack interruption, stagger, hitstun and recovery.
- Lock-on or target assistance, if any.
- Sprint and heavy-attack interactions in the testbed.

Do not carry over RPG-specific assumptions automatically. Define only what is needed for the combat testbed.

## 6. Multiplayer and hit resolution

The client may provide responsive input and visual feedback, but must not be trusted to decide authoritative hits, damage or combat state.

**TBD**
- Hitbox / hit detection approach.
- Server validation and timing model.
- Attack request validation and rate limits.
- Handling latency, simultaneous hits, interruption and conflicting actions.
- Respawn and arena reset behaviour.

## 7. Balance and playtesting principles

- Test with multiple players, not only against stationary dummies.
- Check whether attacks are readable and whether defenders have meaningful responses.
- Look for dominant repetitive strategies and low-risk spam.
- Test different skill levels and latency conditions.
- Distinguish a mechanic that is difficult to use from one that is difficult to master.
- Record observations before changing values; avoid balancing from isolated impressions.
- Prefer clear counterplay over arbitrary cooldowns or excessive restrictions.

## 8. Open design work

The next design work should define the basic M1 chain and its interaction with movement, defence, hit resolution and recovery. Then define the first learned techniques and how training unlocks them. Exact values should be set through controlled playtesting rather than guessed in advance.
