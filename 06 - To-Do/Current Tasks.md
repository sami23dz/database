# Current Tasks

This file tracks active work for the Combat Testbed only.

## Development sequence

Work in order. For each system, finish and approve its design, implement it, test it with real players where applicable, and record the result before moving on.

1. [ ] **Combat foundation and scope** — confirm the first playable combat loop and the minimum actions needed to test it.
2. [ ] **Player controls and input** — implement M1 and the approved supporting inputs on target devices.
3. [ ] **Combat movement and camera** — implement only movement and camera behaviour required for readable, responsive fights.
4. [ ] **Basic M1 attacks** — define and implement attack chain, timing, recovery, interruption and counterplay.
5. [ ] **Hit detection and damage** — define authoritative hit resolution and damage rules.
6. [ ] **Defence** — define and implement approved block, parry and dodge mechanics.
7. [ ] **Combat animation and feedback** — integrate attacks, reactions, hit feedback, sound and readable state cues.
8. [ ] **Learned techniques** — define training unlocks and implement the first approved techniques.
9. [ ] **Multiplayer authority and reliability** — test latency, simultaneous actions, exploits and server validation.
10. [ ] **Playtesting and balance** — run sessions with friends / real players, record findings and iterate.
11. [ ] **Combat test release** — produce a stable, repeatable test experience on the approved platforms.

## Environment

Use a simple flat Roblox test space / Baseplate. Do not build a custom world, progression loop, NPC ecosystem or unrelated content.

## Working rules
- Do not mark a task complete until it passes its acceptance criteria.
- Do not start unrelated RPG systems.
- Do not invent mechanics or numerical values without approval.
- Real-player multiplayer testing is required; solo testing alone cannot validate combat.
