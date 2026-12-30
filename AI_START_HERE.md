# AI Start Here

Read this file first. It is the complete context needed for ordinary work on this repository. **Do not read the rest of the repository unless the owner explicitly asks for a task that needs a particular file.** Older documents describe a larger RPG and will waste context or introduce requirements that do not apply.

## Project
The owner is making a small Roblox multiplayer testing game as a first, manageable project. It is separate from the larger RPG. Its purpose is to build and test gameplay systems with friends and real players. Use a plain Roblox Baseplate; do not spend time building a world.

## Current task
Start from scratch with the basic sword M1 attack. No aura, skills, special moves, training unlocks, RPG progression or extra gameplay systems.

The attack has four parts:
1. **Weapon:** simple sword model, grip and hand attachment.
2. **Animation:** the attack motion; this is currently the biggest production concern.
3. **VFX/SFX:** restrained swing and impact effects and sounds.
4. **Implementation:** input, animation playback, timing, hit detection, damage, networking and server validation.

The first milestone is **one complete, functional, satisfying sword attack**. Do not jump ahead to a full M1 combo. Once the first attack works and has been tested, the owner will decide what comes next.

## Design principles
- Keep the project small and focused on testing systems.
- Do not invent mechanics or treat old RPG documentation as current requirements.
- Separate confirmed decisions from ideas and unanswered questions.
- Be honest about Roblox/Studio limitations and verify platform-specific claims.
- Claude or another coding agent can implement scripts and integrate assets, but should not be assumed to create polished character animation automatically.
- The owner is working primarily from Android. Consider mobile-compatible workflows and clearly identify when a task requires Roblox Studio on a PC or cloud PC.

## How to work
- Read only this file by default.
- Ask before expanding scope.
- For the current M1 task, discuss the design and practical production workflow before implementation.
- If another repository document is genuinely required, open only that specific file and explain why.
