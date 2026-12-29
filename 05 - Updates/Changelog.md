# Changelog

## 2026-12-29 — Player controls and input system approved
- Added the approved Player Controls & Input System specification for the initial mobile and PC release.
- Defined landscape-only mobile controls, Roblox-style floating movement joystick, camera touch ownership and independent multi-touch.
- Specified directional attack gestures, fixed arrow taps, immediate threshold activation, thrust tap and automatic snap-back.
- Defined reusable standard buttons, optional random attack input and default PC keyboard/mouse bindings.
- Added shared input architecture, input-state rules, accessibility/customisation requirements, multiplayer validation requirements and acceptance tests.
- Recorded the attack-control-as-camera-space concept as a future enhancement, excluded from initial implementation.
- Updated the active gameplay implementation sequence.

## 2026-12-29 — Movement and camera direction
- Confirmed three movement paces: walk, run (no stamina cost) and sprint (stamina-consuming); sprinting remains available during combat.
- Confirmed the default sprint heavy-attack input: the normal heavy-attack button automatically triggers the sprint-specific heavy attack while sprinting.
- Confirmed a Settings option to separate the sprint heavy attack onto its own button.
- Confirmed the sprint heavy attack sends the enemy backward; a lunge-style movement/attack has been considered but is not confirmed.
- Confirmed sprinting consumes stamina, while dodging and attacks do not.
- Confirmed that reaching zero stamina immediately ends sprinting and switches the character back to normal running.
- Confirmed stamina regeneration begins after a very brief delay when sprinting stops, then continues during any non-sprinting state or activity, including walking, standing still and crouching; the exact delay and regeneration rate remain TBD.
- Clarified that the sprint heavy attack requires active sprinting at the moment of input; no post-sprint grace window applies.
- Recorded the confirmed third-person free-camera behaviour, with optional Roblox Shift Lock and no automatic enemy lock-on.
- Added a Movement & Traversal system document covering the confirmed RPG-style movement direction, planned basic movement abilities, custom animations and rideable horses.
- Recorded horses as a map-traversal feature in the world design.
- Updated the visual direction and active documentation tasks.

## 2026-12-29 — Documentation gap-filling
- Added project-wide agent instructions and documentation workflow rules.
- Added a reference library structure and evaluation template; no external references have been adopted yet.
- Added current-task, backlog, development-log and decision-log templates.
- Updated the README index.
- Clarified that drag-to-select attack directions remains a proposal in the village prototype checklist.

## 2026-12-29 — Documentation restructuring
- Split the former all-in-one GDD into focused game-plan, design-reference, system and production documents.
- Preserved confirmed rules, proposals and unresolved decisions in their relevant documents.
- Kept the village prototype checklist as a separate implementation milestone.
- Replaced the giant GDD with a concise game overview.

## Previous GDD history
- **0.1 — 27 Dec 2026:** Initial concept GDD based on the creator's description. Recorded world structure, life paths, aura, combat philosophy, NPC approach, multiplayer model and open questions.
- **0.2 — 27 Dec 2026:** Added decisions on mobile-first direction-based combat, sword-only launch, downed state and loss limits, PvP zones, aura awakening, growth, regeneration and mastery, starting sword, physical growth and the capable-fighter test.


## 2026-12-29 — Project pivot: Combat Testbed
- Re-scoped the active project from the full Untitled Knight RPG to a small standalone Roblox multiplayer combat test game.
- Made combat the sole gameplay focus; the environment is a simple flat test space / Roblox Baseplate.
- Marked the original RPG systems and world documents as archived reference rather than active implementation requirements.
- Replaced the active combat direction-based attack input with conventional M1 basic attacks; learned techniques remain separate and are intended to be unlocked through training.
- Recorded the grounded, readable combat direction and the goal of avoiding repetitive attack spam and exaggerated default air-combo conventions.
- Replaced the RPG-wide implementation sequence with a combat-only development and playtesting sequence.
