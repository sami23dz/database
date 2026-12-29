# NPCs, Missions & World Events

## NPC design approach

NPCs use authored dialogue, interaction states, mission chains and reactions. They do not require a full autonomous life simulation.

The goal is to make the world respond clearly to player behaviour while keeping NPC logic understandable and feasible to build.

## NPC interaction states

NPCs may offer different interactions depending on the player's history with them and the current interaction state.

Example mission chain:
1. An NPC offers an initial mission.
2. Completing it makes a second mission available.
3. Further missions may unlock through continued interaction or completion.

This is scripted progression of authored interactions, not proof that the NPC independently lives a simulated life.

## NPC hostility example

If a player attacks an NPC who would otherwise offer missions, that NPC can stop offering missions to that player for the remainder of the current server session.

In the described design, leaving and rejoining can reset that session-specific reaction.

This establishes a temporary server-session state. It does not yet define whether completed mission-chain progress is saved to the player's profile, stored per server or handled another way.

## Persistent world characters

Important NPCs—especially royals associated with a kingdom—should remain recognisably the same established characters across server instances.

A player's persistent knight status remains connected to the relevant royal character and kingdom, even when the player joins a different server.

This does not require every world event or NPC reaction to be globally persistent.

## Mission categories

| Category | Example | Intended player role |
|---|---|---|
| Local village work | Resolve a recurring gang extortion problem | New villager / developing fighter |
| Training interactions | Spar with guards or receive instruction | Any player seeking practice |
| Knight duties | Receive orders from the royal served | Knight or trainee, as appropriate |
| Mercenary contracts | Protect travellers or deal with creatures | Mercenary |
| Independent activities | Explore, fight creatures, help people, build fame | Traveller or any player acting independently |
| World events | Participate in a kingdom conflict or war | Eligible players, depending on event rules |

These are content types, not a final mission catalog.

## Structured world events

NPC wars and major kingdom events are intended to be organised content rather than uncontrolled simulation. They can provide shared activities and make the kingdom feel larger than the player's immediate mission list.

**TBD:** Event schedule, triggering rules, player eligibility, rewards, persistence of event outcomes, and whether events can change ownership or control of locations.
