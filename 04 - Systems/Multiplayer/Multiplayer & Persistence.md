# Multiplayer & Persistence

## Multiplayer model

**CONFIRMED:** The intended structure is a hybrid of authored NPC content and player-driven activity.

Players share server instances, interact with the same established world characters, and can create conflicts or participate in larger events. NPC content provides structure; player activity adds unpredictable stories.

**TBD:** Maximum server population, party/group systems, trading, player factions, PvP rules, safe zones, and how wars between players are initiated or resolved.

## Persistent character progression

A character's major progression and earned identity persist when the player leaves and returns.

Examples of persistent character information:
- Whether the character has become a knight.
- The character's status as a current, former or retired knight.
- The character's progression and development.
- The character's established identity and path.

The exact save-data schema and all persistent fields are TBD.

## Server-session state

Some NPC reactions can be temporary to the current server session. Example: an NPC refuses to offer missions after being attacked, then returns to a reset state after the player leaves and rejoins.

This creates two separate persistence categories:

| State type | Intended lifetime | Example |
|---|---|---|
| Character progression | Across sessions | Becoming and remaining a knight |
| Session interaction state | Current server session, where specified | An NPC temporarily refusing missions after being attacked |

The boundary between profile-persistent quest progress and session-specific NPC reactions must be defined before implementation.

## Cross-server consistency

Important world characters, such as the royals who anchor knight affiliations, should remain consistent across server instances. Their identities and roles are part of the established world fiction.

This does not imply that every NPC's temporary interaction state must be shared between all servers.
