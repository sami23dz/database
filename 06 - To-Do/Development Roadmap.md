# Development Roadmap

**Status:** Planning proposal. This is a sequencing guide, not an approved release schedule or guarantee that every phase will ship.

| Phase | Focus | Exit criterion |
|---|---|---|
| 0. Design validation | Finalise core loop, combat feel, progression model and minimum viable feature set | Design has clear testable rules and a bounded first build |
| 1. Core prototype | Basic movement, one weapon, one training interaction, one opponent | Basic combat and training loop is playable and understandable |
| 2. Village vertical slice | Starting area, NPC interaction, mission chain, basic rewards and initial persistence | A new player can start, train, complete a mission, leave and return with intended progress |
| 3. Progression prototype | Fame, morality, path invitations and first aura prototype | Player sees meaningful consequences of actions and progression choices |
| 4. First kingdom expansion | Main city, additional provinces, creatures and structured events | Starting kingdom supports several activity types |
| 5. Career depth | Knight and mercenary content, independent traveller support, deeper aura learning | Each path has a distinct and worthwhile gameplay loop |
| 6. Multi-kingdom expansion | Additional kingdom maps, docks and inter-kingdom travel | Travel opens a new region without breaking character continuity |
| 7. Live content and refinement | More events, missions, weapons, creatures, balance and UX improvements | Game can expand through repeatable content updates |

## Recommended vertical slice

**PROPOSAL — not an approved feature list.** Build one small section of the starting kingdom that demonstrates the game's identity end to end.

Suggested contents:
1. One village environment and a small surrounding area.
2. A persistent player character with basic progression data.
3. The sword, with direction-based attacks, block, parry and dodge, on mobile.
4. A training interaction and a sparring NPC.
5. One short local mission chain, including an NPC whose interaction state changes after the player attacks them.
6. A first pass at fame and morality tracking.
7. A minimal aura awakening and enhancement prototype to test the core concept early.
8. A simple way to leave and rejoin while retaining character progression.

This slice should test whether the core experience is enjoyable before creating several kingdoms or large quantities of content.

## Prioritisation principles

1. Prioritise features that prove a design pillar.
2. Prefer a small number of complete, testable systems over many shallow systems.
3. Validate combat and aura early.
4. Do not build several kingdom maps before the starting region is enjoyable.
5. Keep persistent character state separate from temporary server-session reactions.
6. Expand content only when the underlying systems can support it reliably.
