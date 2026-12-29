# Movement & Traversal

**Status:** Active only where movement supports combat in the Combat Testbed.

## Scope

Movement exists to support positioning, spacing, approach, retreat and defensive decisions during fights. The testbed does not include horses, exploration traversal or RPG travel systems.

## Existing movement direction

The prior RPG concept established these intended movement capabilities:
- Walking.
- Normal running without stamina consumption.
- Sprinting at a higher pace, consuming stamina.
- Jumping.
- Crouching.
- Dash / dodge movement.

These are retained as design history, not automatically approved testbed requirements. The owner must decide which are necessary for the first combat test.

## Sprinting and stamina history

The prior RPG concept specified that sprinting consumes stamina, while attacks and dodges do not; stamina regenerates after a short delay when sprinting stops. It also specified a sprint-specific heavy attack.

These rules are not automatically carried into the Combat Testbed. Their value should be judged against the testbed's combat goals and approved before implementation.

## TBD
- Required movement states for the first combat build.
- Movement speed, acceleration and deceleration.
- Dodge / dash behaviour and recovery.
- Jump and crouch relevance to combat.
- Sprint availability and stamina rules.
- Movement restrictions during attacks, block, parry, hitstun and recovery.
- Animation transitions and blending.
- Interaction with camera and any target-assistance system.

## Animation requirements

Movement and combat animations must transition coherently. Exact animation list, rig requirements, blending rules and production pipeline remain TBD.
