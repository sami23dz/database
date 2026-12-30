# Current Project — Combat Test Game

**Status:** Confirmed project direction  
**Platform:** Roblox  
**Purpose:** Build a small game to develop and test gameplay systems with friends and real players before returning to the larger RPG project.

## What this project is
A deliberately small multiplayer testing game. It exists to let the owner learn the Roblox development workflow and evaluate mechanics in real play, without the complexity of an open-world RPG.

The world can be a default flat Baseplate. The environment, UI and supporting features should stay minimal unless they are needed to test the systems.

## Immediate scope: basic sword M1
The current task is only the foundation of a normal sword attack:

1. **Weapon:** a simple sword model with a usable grip and correct attachment to the character.
2. **Animation:** a readable, convincing attack animation.
3. **VFX and SFX:** restrained swing and impact feedback.
4. **Implementation:** input, animation playback, attack timing, hit detection, damage, replication and server validation.

The visible production pieces are the weapon, animation, VFX and SFX. The implementation is the underlying system that makes them work correctly.

Build and validate one complete attack first. Do not design or implement a full combo chain until the first attack works well.

## Explicitly excluded for now
- Aura or supernatural systems.
- Skills, special moves or training/unlock systems.
- RPG progression, levels, classes, quests, economy, fame or morality.
- Open-world maps, kingdoms, villages, NPCs, lore or story.
- Extra weapons, game modes or unrelated content.

These are not planned work for the current test game. Do not bring them into the design unless the owner explicitly changes the scope.

## Working approach
- Work on one small system at a time.
- Discuss and confirm design before implementing uncertain mechanics.
- Keep the first test environment simple.
- Test with real players; do not rely on solo testing for multiplayer behaviour.
- Prioritise responsiveness, readable motion, reliable hit registration and fair results.
- Keep documentation short and only create or update files that are needed for the current task.

## Later direction
After the first M1 is complete and tested, the owner will decide what to add next. Do not assume a combo chain, defence system, skills or other mechanics are approved in advance.
