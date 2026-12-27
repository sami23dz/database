# GAME DESIGN DOCUMENT

## Untitled Knight RPG

| Document field | Value |
|---|---|
| Document type | Game Design Document (GDD) |
| Working title | Untitled Knight RPG |
| Version | 0.2 — Combat, aura and village decisions |
| Status | Pre-production / concept definition |
| Last updated | 27 December 2026 |
| Target platform | Roblox |
| Primary genre | Multiplayer open-world fantasy action RPG |
| Visual direction | Stylized medieval fantasy |
| Document owner | Game creator |

> **Document purpose**  
> This document records the game's current design intent: its player experience, world structure, progression paths, combat philosophy, aura system, NPC interactions, and multiplayer structure. It is intended to keep future design and development decisions consistent. It is not yet an implementation specification; unresolved rules and technical decisions are marked **TBD**.

---

## Document conventions

This is a living design document. It should be revised as the design is tested and clarified. Sections should describe the intended player experience and game rules; implementation architecture, data schemas, networking details, and code-level behavior belong in separate technical design documents when development begins.

Decision labels used throughout:

- **CONFIRMED** — explicitly established in the current concept.
- **TBD** — not yet decided; do not treat as an implemented feature.
- **PROPOSAL** — a development recommendation, not an established design decision.

## Table of contents

1. [High concept](#1-high-concept)
2. [Game overview](#2-game-overview)
3. [Design pillars](#3-design-pillars)
4. [Player experience and gameplay loops](#4-player-experience-and-gameplay-loops)
5. [Player progression and life paths](#5-player-progression-and-life-paths)
6. [Aura system](#6-aura-system)
7. [Combat design](#7-combat-design)
8. [World and exploration](#8-world-and-exploration)
9. [NPCs, missions, and world events](#9-npcs-missions-and-world-events)
10. [Reputation and morality](#10-reputation-and-morality)
11. [Multiplayer and persistence](#11-multiplayer-and-persistence)
12. [Art, audio, and presentation](#12-art-audio-and-presentation)
13. [User experience and interface](#13-user-experience-and-interface)
14. [Scope and development approach](#14-scope-and-development-approach)
15. [Design risks and validation questions](#15-design-risks-and-validation-questions)
16. [Open decisions](#16-open-decisions)
17. [Glossary](#17-glossary)
18. [Change log](#18-change-log)

---

# 1. High concept

## 1.1 One-sentence pitch

A multiplayer medieval-fantasy RPG in which players begin as ordinary villagers and build their own lives through training, work, exploration, combat, reputation, and the choice to become a knight, a mercenary, or remain independent.

## 1.2 Game concept

The player enters a large fantasy kingdom as an ordinary person, not as an established hero. They initially have limited fighting ability and must develop through practice, local opportunities, and encounters with the world.

As the player's reputation and fighting ability grow, different opportunities become available. They may be recognised by royalty and enter the service of a kingdom as a knight; work for individuals and organisations as a mercenary; or remain a traveller with no formal allegiance. These are different ways of living in the world, not mandatory steps on a single career ladder.

Combat is intended to reward the player's execution and understanding of their weapon rather than relying on a conventional skill tree. A separate supernatural energy system, **aura**, can awaken through combat and be refined over time. Aura enhances physical capability and weapon attacks, but its usefulness depends on more than simply possessing a large reserve.

The world is shared with other players and populated by authored NPCs, established kingdoms, scripted missions, creatures, and structured world events. It should feel reactive without requiring every NPC to run a fully simulated life.

## 1.3 Genre and format

- **Genre:** Multiplayer open-world fantasy action RPG / sandbox RPG.
- **Setting:** Medieval fantasy, with kingdoms, provinces, royalty, knights, mercenaries, travellers, and creatures.
- **Platform:** Roblox.
- **Structure:** Persistent player progression across sessions, with players sharing server instances and interacting with both players and authored NPC content.
- **Visual direction:** Stylized medieval fantasy.

**CONFIRMED:** Mobile is the first target device.

**TBD:** Camera perspective, other supported devices, target audience, session size, and detailed platform-performance targets.

## 1.4 Core player promise

The player is not told what kind of person they must become. They begin with little status and build a name through the choices they make, the people they help or oppose, the work they accept, the places they visit, and the way they fight.

---

# 2. Game overview

## 2.1 Intended experience

The intended experience combines:

- The gradual satisfaction of developing from an ordinary villager into a capable fighter.
- The freedom to choose an affiliation—or refuse one entirely.
- A combat system in which player ability matters, even when opponents have stronger progression.
- The discovery of aura as a rare and meaningful breakthrough rather than a routine level-up reward.
- A broad fantasy world in which kingdoms, provinces, NPC events, and player-driven conflicts create reasons to travel and build a reputation.
- Long-term character continuity: a player's earned identity remains part of their character when they leave and return.

## 2.2 Player goals

The game supports both immediate and long-term goals.

**Immediate goals** may include training, earning money, completing a local mission, sparring, travelling, hunting creatures, or accepting a contract.

**Long-term goals** may include becoming a recognised knight, becoming a capable or famous mercenary, remaining an independent traveller, improving one's aura, visiting other kingdoms, participating in wars, or pursuing a personal ambition.

There is no single required final objective. Becoming a knight is an important milestone, not the end of the game.

## 2.3 Core differentiators

1. **Career choice without a mandatory career ladder:** Knight, mercenary, and independent traveller are distinct paths.
2. **Player-executed combat:** Combat capability is not primarily gated behind an unlockable list of attacks.
3. **Aura as a layered mastery system:** Capacity, density/pressure, control/output, and refinement contribute different qualities.
4. **Earned social identity:** A character's status and affiliations are part of their persistent identity.
5. **Responsive authored world:** NPCs and events react through designed states and scripts rather than full life simulation.

---

# 3. Design pillars

These pillars should guide feature decisions. A proposed feature that strongly conflicts with one of them should be reconsidered.

## 3.1 Earn your place in the world

The player starts as an ordinary villager. Status, recognition, formal roles, and access to opportunities should emerge from play rather than being granted immediately.

## 3.2 Player skill matters

The combat system should give players room to improve through execution, timing, awareness, and weapon familiarity. Character progression can create advantages, but it should not replace player skill.

## 3.3 Freedom of identity

The player is not forced to become a knight or mercenary. Independent play must remain a legitimate way to experience the game, even if it requires more self-directed effort to learn aura.

## 3.4 Power has depth, not just size

Aura is not a single number. A large reserve does not automatically mean efficient control, and refinement matters alongside raw strength.

## 3.5 A world that reacts without pretending to be a full simulation

NPCs should have authored roles, interactions, mission chains, and understandable reactions. The game does not need to simulate every NPC's private life, schedule, or independent ambitions.

---

# 4. Player experience and gameplay loops

## 4.1 Moment-to-moment loop

A typical short loop is:

1. Choose an activity or opportunity.
2. Travel to the relevant place or character.
3. Train, interact, fight, explore, or complete the objective.
4. Receive an outcome such as money, recognition, access to another interaction, or progress toward a personal goal.
5. Decide what to pursue next.

The exact reward rules and activity durations are **TBD**.

## 4.2 Long-term loop

**Explore → practise and fight → build ability and reputation → gain new opportunities → choose or change direction → explore further.**

The loop should remain open-ended. The player can continue developing after becoming a knight or reaching a recognised mercenary status.

## 4.3 Activity categories

| Activity | Purpose in the experience | Current design status |
|---|---|---|
| Training | Improve fighting ability through practice | Confirmed concept; exact mechanics TBD |
| Sparring | Practise against guards or other suitable opponents | Confirmed |
| Local missions | Give new players practical reasons to engage with the village | Confirmed examples; content volume TBD |
| Street encounters | Allow players to challenge NPCs that can fight back | Confirmed concept; consequences and rules TBD |
| Mercenary contracts | Provide paid work such as protection and creature-related jobs | Confirmed |
| Creature hunting | Offer combat and exploration beyond settlements | Confirmed |
| Travel | Open access to other provinces and kingdoms | Confirmed concept |
| Wars and world events | Create larger conflicts involving players and/or NPCs | Confirmed concept; event rules TBD |

---

# 5. Player progression and life paths

## 5.1 Progression philosophy

Progression is not a single linear sequence in which every player must become a knight. A player's path is shaped by their decisions, reputation, fighting development, and willingness to affiliate with an organisation.

The initial villager experience introduces the world and provides ways to become a competent fighter. After that, the player can pursue one of several broad directions. The paths can offer different opportunities without making one inherently superior to the others.

## 5.2 Starting state: villager

**CONFIRMED:** Every player begins as an ordinary villager rather than immediately receiving a knight or mercenary role.

The village provides early opportunities to practise, earn money, and deal with local problems.

### Example early activities

- Complete a mission involving a gang that regularly extorts a local bar.
- Receive payment for resolving the local problem.
- Train independently without accepting a mission.
- Ask guards to train or spar with the player.
- Spar with guards as a way to practise.
- Challenge certain NPCs who are capable of fighting back.

These are examples of the intended early-game activity mix, not a complete mission list.

**CONFIRMED:** The tutorial gives the player a wooden training sword. A real sword has to be earned.

**TBD:** Starting funds, initial combat capability, and the rest of the tutorial.

## 5.3 Becoming a capable fighter

After sufficient development, the player reaches a level of fighting competence at which more advanced opportunities become available. **CONFIRMED:** The player becomes a capable fighter by beating the head guard in a spar.

At this stage, the player may pursue mercenary work, attract attention from royalty, or continue independently.

### Physical growth

**CONFIRMED:** There are no character levels. Health and stamina grow through physical training, which everyone can access, up to a cap that no one can exceed.

## 5.4 Knight path

### Entry

A royal or other relevant figure may recognise the player and offer a place in royal service. The invitation is an earned opportunity rather than an automatic class selection at character creation.

A new recruit may begin as a **knight trainee** rather than immediately becoming a fully established knight.

### Training and progression

A trainee is trained by an existing knight. This provides formal instruction, including an introduction to aura and methods that make learning and developing aura easier.

### Role and activities

A knight is associated with a royal and may:

- Receive orders from the royal they serve.
- Be called to participate in wars and other important events.
- Take part in the kingdom's broader conflicts and activities.
- Continue travelling, fighting, and building a reputation.

Royal orders are intended to occur sometimes, but not so constantly that they become the player's only activity.

### Leaving the path

A player who stops being a knight retains the history of that role. Their status may become **ex-knight** or **retired knight**. Leaving the role does not erase the fact that the character previously earned it.

**TBD:** Whether a player can rejoin the same royal service, join a different royal, or face specific consequences for leaving.

## 5.5 Mercenary path

### Entry

A capable fighter can pursue paid work as a mercenary. The player can receive contracts from individuals and organisations.

### Example contracts

- Protect a person or group during a journey.
- Deal with a creature threatening an area or route.
- Complete a target-related contract.
- Accept other work offered by organisations or individuals.

### Role and activities

Mercenaries can be called to wars and major conflicts much like knights, but their participation is based on paid work rather than royal allegiance. They can travel, hunt creatures, accept contracts, and build a reputation.

Mercenary work is not restricted to noble or benevolent jobs. Players may receive morally questionable work depending on their standing and choices.

**TBD:** Contract generation, payment rules, employer systems, contract failure, and whether mercenaries can belong to organisations or operate independently.

## 5.6 Independent traveller path

A player does not have to join either knights or mercenaries.

A traveller can roam the world, explore, fight, hunt, help people, and build fame without entering a formal organisation.

The main trade-off is access to structured work and formal aura instruction:

- Travellers do not receive the regular knight mission structure.
- Travellers do not receive mercenary contracts as a member of that path.
- Travellers do not receive the same formal aura training provided through those affiliations.
- Travellers can still progress and build a name through independent activity.
- Learning aura as a traveller is more self-directed and difficult, rather than being blocked entirely.

The traveller path is intentionally viable, not a failed or incomplete version of the other paths.

## 5.7 Player-created ambitions and affiliations

The concept allows players to pursue personal goals and create their own stories rather than only following official mission chains. The possibility of player-created factions or organisations has been raised, but the exact feature set is **TBD**.

## 5.8 Path comparison

| Path | Formal affiliation | Structured work | Aura learning | Long-term identity |
|---|---|---|---|---|
| Knight | Royal service | Royal missions and war participation | Formal training from an experienced knight | Knight; may later become ex-knight or retired knight |
| Mercenary | Paid work / organisation, depending on contract | Contracts from people and organisations | Path-specific formal instruction | Mercenary reputation and work history; exact titles TBD |
| Traveller | None required | No dedicated knight missions or mercenary contracts | Independent learning; more difficult | Independent reputation and personal goals |

**Design rule:** The paths should differ in access, obligations, and learning opportunities—not simply in which one has the highest stat bonuses.

---

# 6. Aura system

## 6.1 Overview

Aura is a supernatural energy that a character may awaken and develop. It is not automatically available to every new player and is not unlocked through an ordinary level-up tree.

**CONFIRMED:** Aura can awaken through combat. The breakthrough is random, and the awakening unlocks the character's core, which allows the character to generate and store aura.

**CONFIRMED awakening rules:**

- **Eligibility:** A combined score of damage dealt, damage taken, spars and kills must reach a threshold. This requires fighting different opponents and taking damage.
- **Anti-farming:** Each repeat fight against the same opponent counts for less, down to zero for the day.
- **The roll:** Once eligible, the hit that drops the player to 0 health in a real fight has a 50% chance to awaken aura. Spars add to the score but never roll.
- **Breakthrough:** On success the player survives with 10 seconds of maximum aura, showing how strong they can become. When it ends they drop into the downed state.
- **After:** The aura stays unlocked, even if the player is then finished.

**TBD:** Score threshold and weighting.

## 6.2 Core

The core is the character's internal source and storage structure for aura.

- It enables aura generation.
- It stores the aura a character can use.
- Core size determines aura capacity: a larger core can hold more aura.

**CONFIRMED:** Capacity grows after awakening (see 6.7).

**TBD:** The visual representation of the core.

## 6.3 Aura properties

Aura has multiple distinct properties. They should not be collapsed into one generic power stat.

| Property | Meaning | Design implication |
|---|---|---|
| Capacity | How much aura the core can store | A larger capacity allows a larger reserve, but does not automatically guarantee efficient use |
| Density / pressure | How concentrated, thick, or forceful the aura is | Contributes to the aura's strength and presence |
| Control / output | How much aura the character can control and release | Determines how effectively stored aura can be directed or put into use |
| Polishing | A refinement process, not a separate stat | Makes aura smoother and easier to manipulate and release |

The relationship between density, pressure, control, and output needs to be tuned carefully. The intended principle is that raw density alone is not the same as practical combat effectiveness.

## 6.4 Polishing and refinement

Polishing is the process of refining aura so that it becomes smoother and easier to use.

A highly dense but rough aura may be difficult to release or control efficiently. A smoother, well-polished aura can be more useful because the character can manipulate and release it more effectively.

The creator's current analogy compares aura to a crystal containing liquid: the structure itself is not what the user releases most effectively; the usable flow within it is what matters. This is a conceptual explanation, not yet a fully defined piece of in-world lore.

**Core design principle:** More raw power is not automatically better if the character cannot control or release it efficiently.

## 6.5 Learning aura

The three life paths have different access to aura instruction:

- Knights receive formal training from an experienced knight.
- Mercenaries receive a different form of basic training through their path.
- Travellers must discover and learn aura independently, making the process more difficult but still possible.

The exact teaching methods and how they affect learning speed or control are **TBD**.

## 6.6 Aura in combat

Aura enhances existing physical and weapon capabilities rather than replacing the underlying combat system.

Intended uses include:

- Increasing physical speed, strength, and durability.
- Strengthening weapon attacks.
- Extending the effective reach of certain attacks beyond the physical weapon.
- Allowing a sword attack to project an aura-based slash beyond normal sword reach.
- Allowing a thrust to extend beyond the weapon's physical reach.
- Enhancing arrows so that they can penetrate protection that an ordinary arrow would not.

These are fictional game effects. Exact attack behaviours, visual effects, costs, ranges, and balance limits are **TBD**.

## 6.7 Aura progression and mastery

Aura becomes stronger and more useful through fighting, development, control practice, and polishing. A newly awakened knight should not be equivalent to a veteran knight simply because both possess aura.

A veteran may have a more developed core, greater capacity, stronger pressure, better control, and more refined aura. The intended difference is substantial, while still leaving room for skill and tactical decisions by the player.

**CONFIRMED:** Each property grows from its own use:

| Property | Grows by |
|---|---|
| Capacity | Spending aura |
| Density / pressure | Taking hits while aura is active |
| Control / output | Landing aura attacks |
| Polishing | Meditation |

**TBD:** Growth rates, maximum values, and limits against grinding.

## 6.8 Aura use and regeneration

**CONFIRMED:**

- Aura regenerates more slowly while active.
- Aura attacks drain it.
- It does not regenerate at all during PvP.

**TBD:** Regeneration rates and attack costs.

## 6.9 Mastery: becoming one with the weapon

**CONFIRMED:**

- Requires every aura property to be maxed, including polishing.
- The master can create a weapon purely from aura, at no cost.
- Aura is always on and regenerates at the normal (inactive) rate, still not during PvP.
- Aura attacks cost less.
- The aura weapon has a small damage bonus.
- The aura weapon fades when aura reaches zero.

**TBD:** Exact damage bonus (suggested: about 15%) and cost reduction.

---

# 7. Combat design

## 7.1 Combat philosophy

Combat should reward the player's own ability rather than relying on a conventional skill tree that unlocks a fixed list of attacks.

Weapons have different attack characteristics and available attack patterns. The player's performance depends on how well they execute, combine, and choose from the attacks available to them.

A player who understands the combat system and performs well should be able to defeat multiple weaker opponents and, with sufficient skill, challenge opponents with aura. Fighting aura users should remain considerably more difficult for a character without aura.

## 7.2 Weapon identity

Different weapon categories should feel distinct through their handling and available attacks.

The sword is the current example: it may support attacks such as broad or vertical slashes and attacks from different angles. This is an illustration of weapon-specific attack variety, not a final move list.

**CONFIRMED:**

- The first release and prototype use the sword only. Other weapons come later.
- Combat is designed for mobile first.
- Attacks are direction-based.
- Defensive actions are block, parry and dodge.

**PROPOSAL:** Hold the attack button and drag to choose left slash, right slash, overhead or thrust, so attacking does not clash with camera swipes. Blocking stops most frontal damage and drains stamina, parrying is a tap just before the hit that staggers the attacker, and dodging costs stamina.

**TBD:** Weapon statistics, animation requirements, stamina values, hit detection, recovery windows, and balancing.

## 7.3 No traditional skill tree

The intended combat design avoids a conventional tree in which the player spends points to unlock every new attack.

Instead:

- Weapons define the kinds of attacks they can perform.
- The player develops skill by learning and executing the combat system.
- Character attributes and aura can improve performance, but do not replace player execution.
- A player's ability to win difficult encounters should depend on more than their character's accumulated progression.

## 7.4 Relationship between combat and aura

| Combat layer | Without aura | With aura |
|---|---|---|
| Weapon attacks | Uses the weapon's ordinary attack capabilities | Existing attacks can be enhanced and may gain aura effects |
| Effective reach | Limited by the weapon and ordinary attack design | Certain attacks can extend beyond physical reach |
| Physical capability | Based on the character's ordinary physical development | Aura can enhance speed, strength, and durability |
| Ranged effects | Based on the weapon's ordinary capabilities | Aura can create projected attacks or enhance projectiles |

Aura should amplify the combat system, not turn every weapon into the same generic magic tool.

## 7.5 Combat balance principles

- Higher progression should provide meaningful advantages without making player execution irrelevant.
- Aura should be powerful, but a non-aura player should not be automatically helpless in every encounter.
- The difference between a new aura user and a veteran aura user should come from several properties, not a single level number.
- Weapon identity should remain readable after aura is introduced.

**TBD:** Item loss and the consequences of attacking neutral NPCs. Defeat and PvP rules are in 7.6 and 7.7.

## 7.6 Downed state and defeat

**CONFIRMED:**

- At 0 health a player drops to the floor, where anyone can finish them.
- If nobody finishes them within 30 seconds, they get up with low health.
- A finished player respawns and loses some fame and money. A downed player who gets up loses neither.
- One defeat takes at most 5% of carried money and a small amount of fame.
- One player can take from the same victim only once a day.

**PROPOSAL:** Spars and training cost nothing, and fame and money never go below zero.

## 7.7 PvP rules

**CONFIRMED:**

- PvP is allowed everywhere outside towns.
- Inside towns there is no open PvP, only duels.
- New players are protected until they reach a set fame level. Protection ends early if they attack someone.

**TBD:** The protection threshold.

---

# 8. World and exploration

## 8.1 World structure

Each kingdom has its own large, continuous map.

A kingdom map contains a main city and other provinces or settlements spread across the surrounding lands. The world is not planned as one single map containing every kingdom.

### Kingdom map model

- One large map represents one kingdom.
- A main city acts as a major location within that kingdom.
- Other provinces and lands are distributed across the same map.
- The map has a boundary where the land reaches the sea.
- Docks at the coast provide the transition point for travelling to another kingdom.

The exact number of kingdoms, province count, map dimensions, and travel distances are **TBD**.

## 8.2 Inter-kingdom travel

To reach another kingdom, the player must travel to the appropriate coastal boundary and use a dock or port.

The player can arrange or pay for passage through the game's travel options. The journey is represented as a world activity connected to a physical location, rather than being presented only as an unrestricted teleport menu.

**TBD:** Whether voyages are shown in real time, represented by a transition, or use a short travel sequence; travel costs; route availability; and whether travel can be interrupted by events.

## 8.3 Exploration motivations

Exploration is supported by:

- Discovering other provinces and settlements.
- Finding creatures and opportunities outside the main city.
- Meeting different NPCs and accessing different mission chains.
- Building fame beyond the player's starting area.
- Taking part in conflicts and events.
- Travelling between kingdoms.

Regional themes, cultures, architecture, climates, and kingdom identities have not yet been specified.

## 8.4 World conflicts

The world supports both structured NPC conflicts and player-driven conflicts.

- **NPC conflicts:** More structured and presented as authored world events.
- **Player conflicts:** Can emerge between players or player groups and may be less predictable.

The game is not intended to simulate every political, military, or economic process continuously. Major NPC wars and events can be designed and scheduled as content.

---

# 9. NPCs, missions, and world events

## 9.1 NPC design approach

NPCs use authored dialogue, interaction states, mission chains, and reactions. They do not require a full autonomous life simulation.

The goal is to make the world respond clearly to player behaviour while keeping NPC logic understandable and feasible to build.

## 9.2 NPC interaction states

NPCs may offer different interactions depending on the player's history with them and the current state of the interaction.

Example mission chain:

1. An NPC offers an initial mission.
2. Completing it makes a second mission available.
3. Further missions may unlock through continued interaction or completion.

This is a scripted progression of authored interactions, not proof that the NPC is independently living a simulated life.

## 9.3 NPC hostility example

If a player attacks an NPC who would otherwise offer missions, that NPC can stop offering missions to that player for the remainder of the current server session.

In the described design, leaving and rejoining can reset that session-specific reaction.

This example establishes a temporary server-session state. It does not yet define whether completed mission-chain progress is saved to the player's profile, stored per server, or handled another way.

## 9.4 Persistent world characters

Important NPCs—especially royals associated with a kingdom—should be recognisably the same established characters across server instances.

A player's persistent knight status remains connected to the relevant royal character and kingdom, even when the player joins a different server.

This does not require every world event or NPC reaction to be globally persistent.

## 9.5 Mission categories

| Category | Example | Intended player role |
|---|---|---|
| Local village work | Resolve a recurring gang extortion problem | New villager / developing fighter |
| Training interactions | Spar with guards or receive instruction | Any player seeking practice |
| Knight duties | Receive orders from the royal served | Knight or trainee, as appropriate |
| Mercenary contracts | Protect travellers or deal with creatures | Mercenary |
| Independent activities | Explore, fight creatures, help people, build fame | Traveller or any player acting independently |
| World events | Participate in a kingdom conflict or war | Eligible players, depending on event rules |

The table describes content types, not a final mission catalog.

## 9.6 Structured world events

NPC wars and major kingdom events are intended to be organised content rather than uncontrolled simulation. They can provide shared activities and make the kingdom feel larger than the player's immediate mission list.

**TBD:** Event schedule, triggering rules, player eligibility, rewards, persistence of event outcomes, and whether events can change ownership or control of locations.

---

# 10. Reputation and morality

## 10.1 Fame

Fame represents how widely the character is known and contributes to the character's identity in the world.

Building fame can come from activities such as fighting, completing work, hunting creatures, helping people, and participating in larger conflicts. The exact fame calculation and decay rules are **TBD**.

Fame is one of the factors that may lead important NPCs or royals to notice the player. No exact invitation threshold has been established.

## 10.2 Morality meter

The game includes a morality-related meter that tracks whether the player's actions are considered good or bad.

Moral standing can influence the kinds of work offered to a player. For example:

- A mercenary with a bad standing may receive more questionable jobs.
- Knights are not automatically good; a knight can also behave badly.
- A mercenary is not automatically bad; a mercenary can act honourably.

The system should not equate a job title with a fixed moral identity.

**TBD:** Meter range, action values, thresholds, decay, NPC knowledge, consequences, and whether moral standing is global or varies by kingdom or organisation.

## 10.3 Distinction between fame and morality

Fame and morality should remain conceptually separate:

- **Fame:** How known or recognised the character is.
- **Morality:** How the character's actions are judged by the game's moral system.

A character may be famous for good deeds or infamous for bad ones. The exact presentation of that distinction is **TBD**.

---

# 11. Multiplayer and persistence

## 11.1 Multiplayer model

**CONFIRMED:** The intended structure is a hybrid of authored NPC content and player-driven activity.

Players share server instances, interact with the same established world characters, and can create conflicts or participate in larger events. NPC content provides structure; player activity adds unpredictable stories.

**TBD:** Maximum server population, party/group systems, trading, player factions, PvP rules, safe zones, and how wars between players are initiated or resolved.

## 11.2 Persistent character progression

A character's major progression and earned identity persist when the player leaves and returns.

Examples of persistent character information include:

- Whether the character has become a knight.
- The character's status as a current, former, or retired knight.
- The character's progression and development.
- The character's established identity and path.

The exact save-data schema and all persistent fields are **TBD**.

## 11.3 Server-session state

Some NPC reactions can be temporary to the current server session. The example established in this concept is an NPC refusing to offer missions after being attacked, then returning to a reset state after the player leaves and rejoins.

This creates two separate persistence categories:

| State type | Intended lifetime | Example |
|---|---|---|
| Character progression | Across sessions | Becoming and remaining a knight |
| Session interaction state | Current server session, where specified | An NPC temporarily refusing missions after being attacked |

The boundary between profile-persistent quest progress and session-specific NPC reactions must be defined before implementation.

## 11.4 Cross-server consistency

Important world characters, such as the royals who anchor knight affiliations, should remain consistent across server instances. Their identities and roles are part of the established world fiction.

This does not imply that every NPC's temporary interaction state must be shared between all servers.

---

# 12. Art, audio, and presentation

## 12.1 Visual direction

**CONFIRMED:** Stylized medieval fantasy.

The visual identity should support a world of villages, large cities, castles, provinces, ports, knights, mercenaries, travellers, and supernatural aura.

The desired result is a recognisable fantasy world rather than a purely realistic historical simulation.

**TBD:** Specific art references, colour palette, character proportions, environment detail level, material style, lighting approach, animation style, VFX language, and performance budgets.

## 12.2 Key visual subjects

The following subjects are central to the game's visual identity and should eventually receive concept-art references:

- A village where the player begins.
- A major city and royal/castle environment.
- Roads and settlements connecting different provinces.
- Coastal docks and sea travel points.
- Knights, trainees, mercenaries, travellers, guards, and civilians.
- Creatures inhabiting the wider world.
- Aura in its awakened, rough, refined, and actively used states.
- Large-scale kingdom events and conflicts.

## 12.3 Aura visual readability

Aura visuals should communicate differences between raw strength and refinement. A character with high pressure but rough aura should not necessarily look identical to a character whose aura is smooth and controlled.

The final visual language is **TBD**, but visual effects should help players read the aura's intensity and the character's control without obscuring combat readability.

## 12.4 Audio

**TBD:** Music direction, regional ambience, combat sound, weapon audio, creature sounds, aura audio cues, NPC dialogue presentation, and accessibility options such as volume controls and subtitles.

---

# 13. User experience and interface

This section records known experience requirements and avoids inventing a finished interface before the game flow is tested.

## 13.1 Interface requirements implied by the design

The game will eventually need ways for players to:

- Identify and interact with NPCs.
- Understand available missions, contracts, and royal orders.
- See their current affiliation and status.
- Track fame and morality.
- Understand their aura and its separate properties once awakened.
- Access travel options at docks.
- Understand important world events and participation opportunities.
- Manage character information and progression.

## 13.2 Interface decisions still open

**TBD:** HUD layout, inventory, equipment interface, quest log, map, travel interface, character sheet, aura interface, interaction prompts, dialogue presentation, notification rules, mobile controls, accessibility, and settings.

---

# 14. Scope and development approach

## 14.1 Scope warning

The complete concept is ambitious for a first Roblox project. Its largest interacting systems are persistent multiplayer progression, player-skill combat, aura refinement, several career paths, multiple large kingdom maps, authored NPC mission chains, and large-scale events.

The design should be protected by building and validating a small playable slice before expanding the world. The goal is not to remove the larger vision, but to prove its most distinctive systems in a manageable environment.

## 14.2 Recommended vertical slice

**PROPOSAL — not yet an approved feature list.** Build one small section of the starting kingdom that can demonstrate the game's identity end to end.

Suggested contents:

1. One village environment and a small surrounding area.
2. A persistent player character with basic progression data.
3. The sword, with direction-based attacks, block, parry and dodge, on mobile.
4. A training interaction and a sparring NPC.
5. One short local mission chain, including an NPC whose interaction state changes after the player attacks them.
6. A first pass at fame and morality tracking.
7. A minimal aura awakening and enhancement prototype to test the core concept early.
8. A simple way to leave and rejoin while retaining character progression.

This slice is intended to answer whether the core experience is enjoyable before creating several kingdoms or a large quantity of content.

## 14.3 Suggested production phases

| Phase | Focus | Exit criterion |
|---|---|---|
| 0. Design validation | Finalise the core loop, combat feel, progression model, and minimum viable feature set | The design has clear testable rules and a bounded first build |
| 1. Core prototype | Basic movement, one weapon, one training interaction, one opponent | The basic combat and training loop is playable and understandable |
| 2. Village vertical slice | Starting area, NPC interaction, mission chain, basic rewards, initial persistence | A new player can start, train, complete a mission, leave, and return with the intended progress |
| 3. Progression prototype | Fame, morality, path invitations, and first aura prototype | The player can see meaningful consequences of actions and progression choices |
| 4. First kingdom expansion | Main city, additional provinces, creatures, and structured events | The starting kingdom supports several different activity types |
| 5. Career depth | Knight and mercenary content, independent traveller support, deeper aura learning | Each path has a distinct and worthwhile gameplay loop |
| 6. Multi-kingdom expansion | Additional kingdom maps, docks, and inter-kingdom travel | Travel opens a new region without breaking character continuity |
| 7. Live content and refinement | More events, missions, weapons, creatures, balance, and UX improvements | The game can be expanded through repeatable content updates |

These phases are sequencing recommendations. They do not establish a release schedule or guarantee that every phase will ship.

## 14.4 Feature prioritisation principles

When choosing what to build next:

1. Prioritise features that prove a design pillar.
2. Prefer a small number of complete, testable systems over many shallow systems.
3. Validate combat and aura early because they define much of the game's identity.
4. Do not build several kingdom maps before the starting region is enjoyable.
5. Keep persistent character state separate from temporary server-session reactions.
6. Expand content only when the underlying systems can support it reliably.

## 14.5 Separate technical documentation

When implementation begins, create supporting documents rather than turning this GDD into a code manual. Expected companion documents include:

- **Technical Design Document (TDD):** Roblox architecture, services, client/server responsibilities, data storage, networking, security, and performance constraints.
- **Combat Feature Specification:** Inputs, states, hit rules, timing, feedback, and weapon-specific behaviour.
- **Aura Feature Specification:** Awakening conditions, core data, property progression, polishing, costs, and effects.
- **Progression and Economy Specification:** Fame, morality, rewards, career access, money, and contracts.
- **World and Quest Bible:** Kingdom layouts, important NPC profiles, mission chains, creatures, and event scripts.
- **UI/UX Specification:** Screen flows, HUD, menus, interaction prompts, and device-specific controls.

---

# 15. Design risks and validation questions

This section identifies areas that could weaken the experience if left unresolved. These are design risks, not claims that the problems have already occurred.

## 15.1 Random aura awakening

**Risk:** Even with an eligibility score, a 50% roll can feel unlucky, and players may try to force it by losing on purpose.

**Validation question:** Is the score threshold hard to farm, and does a failed roll still feel like progress?

## 15.2 Player skill versus character power

**Risk:** If character progression creates too large a gap, player skill may stop mattering. If progression barely matters, aura development and long-term growth may feel unrewarding.

**Validation question:** How much advantage should experience, physical development, and aura provide over a less developed but mechanically skilled player?

## 15.3 Career-path viability

**Risk:** If knight and mercenary content provides much more reliable rewards or progression, the traveller path may become a deliberately inferior choice despite the stated design intent.

**Validation question:** What meaningful activities and rewards sustain independent players without giving them the same formal mission systems?

## 15.4 Persistent versus temporary state

**Risk:** Confusion between profile progress and server-session reactions can create inconsistent NPC behaviour or lost mission progress.

**Validation question:** Which parts of a mission chain are saved to the player, and which reactions reset when the player rejoins?

## 15.5 Scope and content production

**Risk:** Multiple large maps, career paths, aura progression, many NPC chains, creatures, and wars can create a very large content burden.

**Validation question:** What is the smallest complete release that still expresses the game's core identity?

## 15.6 Morality and player freedom

**Risk:** A morality system can feel punitive if players cannot understand why an action changed their standing or why certain jobs became available.

**Validation question:** How visible should the meter be, and how clearly should the game communicate its effects?

## 15.7 Multiplayer conflict

**Risk:** Player-driven wars and unrestricted aggression can disrupt players who are trying to explore, train, or complete missions.

**Validation question:** Are new-player protection and the loss limits enough when PvP is allowed everywhere outside towns, especially against groups?

---

# 16. Open decisions

The following questions are intentionally left unanswered. They should be decided through design work and testing rather than filled with arbitrary assumptions.

## 16.1 Core game

- What is the final game title?
- What is the target audience and intended session length?
- What camera perspective will the game use?
- What is the intended server population?
- What is the intended minimum playable release?

## 16.2 Character and progression

- Can players change between mercenary and traveller freely?
- Can a former knight return to royal service?
- Can players found or lead factions, companies, or other organisations?

## 16.3 Combat

- What are the stamina values, and are there other combat resources such as posture?
- How are neutral NPC attacks handled beyond the temporary mission refusal example?

## 16.4 Aura

- Can a character awaken aura only once?
- What are the aura regeneration rates and attack costs?
- How do knight and mercenary training methods differ, now that properties grow through use?
- How does a traveller discover aura without formal instruction?

## 16.5 World and content

- How many kingdoms are planned?
- How many provinces and major settlements should each kingdom contain?
- What distinguishes each kingdom culturally and visually?
- What creatures exist, and how are they distributed?
- How are NPC wars and other world events started and resolved?
- Can world events permanently change the map or political state?
- How does travel work in practice, and what does it cost?

## 16.6 Missions, fame, morality, and economy

- How are missions generated and unlocked?
- Which mission progress is persistent?
- How is fame earned and used?
- What actions affect morality, and how does morality influence available work?
- Is morality global, kingdom-specific, or organisation-specific?
- What currencies and expenses exist?
- How are contracts paid, failed, abandoned, or completed?

## 16.7 Multiplayer and live operation

- How are player groups and factions represented?
- How are player wars declared, joined, and ended?
- How is cheating or exploit abuse handled?
- What data must be saved, and how are save failures handled?
- What is the intended update and live-event cadence?

## 16.8 Presentation and accessibility

- What is the final art reference board and palette?
- What are the animation and visual-effects standards?
- What music and sound direction should each region have?
- What UI information must always be visible?
- What accessibility and device-specific options are required?

---

# 17. Glossary

| Term | Definition in this document |
|---|---|
| Aura | Supernatural energy that can awaken through combat and enhance physical and weapon capabilities |
| Core | The internal structure unlocked by aura awakening; it generates and stores aura |
| Capacity | The amount of aura a core can store |
| Density / pressure | The concentration, thickness, or forcefulness of aura |
| Control / output | The character's ability to manipulate and release aura |
| Polishing | Refining aura so it becomes smoother and more efficient to control and release |
| Knight trainee | A recruit receiving instruction from an established knight |
| Knight | A player serving a royal within a kingdom |
| Ex-knight / retired knight | A former knight who retains the history of having held that role |
| Mercenary | A player who takes paid work from individuals or organisations |
| Traveller | A player who remains independent and is not required to join a formal path |
| Fame | A measure of how widely the character is known |
| Morality meter | A system tracking the moral quality of the player's actions |
| Downed | The state at 0 health, in which a player can be finished |
| Aura weapon | A weapon made of aura, available after full mastery |
| Session state | Temporary state that belongs to the current server session rather than the player's long-term character record |

---

# 18. Change log

| Version | Date | Changes |
|---|---|---|
| 0.1 | 27 Dec 2026 | Initial concept GDD based on the creator's current description. Records the world structure, life paths, aura system, combat philosophy, NPC approach, multiplayer model, and open design questions. |
| 0.2 | 27 Dec 2026 | Added decisions on mobile-first direction-based combat, sword-only launch, downed state and loss limits, PvP zones, aura awakening, growth, regeneration and mastery, starting sword, physical growth and the capable-fighter test. |

---

## Documentation references

The structure of this document follows common modern GDD practices: establish the vision and design pillars first, define the core loop, document systems and content, and keep unresolved decisions visible. There is no single universal GDD template; the document should be adapted to the project and maintained as the design changes.

- [GitBook — How to write a game design document](https://www.gitbook.com/blog/how-to-write-a-game-design-document) — explains the role of a GDD as a shared source of truth, the distinction between a GDD and a technical design document, and the practice of keeping a modern GDD concise, searchable, and up to date.
- [White Cube Studios — Game Design Blueprint](https://www.whitecubestudios.com/gdd-templates/) — provides a modular structure covering project scope, game structure, mechanics, narrative, technology requirements, and operations, and recommends keeping the document useful and current.
- [IGDA Game Submission Guide](https://irafay.com/classes/CS144/Files/Pitch%20Guide%20IGDA%20Game%20Submissions.pdf) — a reference for high-level game overview sections such as story, mechanics, game flow, controls, interface, art, audio, multiplayer, online features, and milestones.

*End of document.*
