# Current Tasks

This file tracks active work only. Move deferred or unapproved ideas to Backlog.md.

## Gameplay implementation sequence

Work through the gameplay checklist in order. For each system: complete and approve its documentation, implement it to the documented quality, test it against acceptance criteria, then move to the next system.

1. [ ] Player Controls & Input System — documentation approved; implement and test against [Player Controls & Input System](../04%20-%20Systems/Controls/Player%20Controls%20%26%20Input%20System.md).
2. [ ] Camera System — begin only after item 1 passes its acceptance criteria.
3. [ ] Character Movement.
4. [ ] Stamina System.
5. [ ] Combat System.
6. [ ] Health, Damage & Defeat.
7. [ ] Aura System.
8. [ ] Physical Progression & Character Development.
9. [ ] Weapons & Equipment Mechanics.
10. [ ] NPC Behaviour & Enemy AI.
11. [ ] Interaction & Dialogue.
12. [ ] Missions, Contracts & Activities.
13. [ ] Player Progression & Life Paths.
14. [ ] Fame & Morality.
15. [ ] Economy & Currency.
16. [ ] Horses & Mounted Gameplay.
17. [ ] Multiplayer Gameplay Rules.
18. [ ] Game UI & Gameplay Feedback.
19. [ ] Gameplay Data & Persistence.
20. [ ] Gameplay Technical Architecture.
21. [ ] Gameplay Testing & Balancing.

## Immediate implementation notes
- Implement item 1 from its approved specification; do not skip ahead to item 2.
- Upload the three control visual references to 02 - Design & Reference/Controls/:
  - Standard Button.png
  - Directional Attack Button.png
  - Random Attack Button.png
- The attack-control-as-camera-rotation-space concept is deferred and excluded from the initial implementation.

## Working rules
- Keep this list short and limited to active work.
- Each task should have a clear outcome.
- Do not mark a task complete until its implementation has passed the relevant acceptance criteria and the result is recorded in the relevant source document.
- Do not turn later checklist items into implementation scope while an earlier item remains incomplete.
