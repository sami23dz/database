# Open Decisions

This file collects unanswered design questions. Do not silently fill these in while implementing. Resolve them through explicit design decisions and testing.

## Core game
- What is the final game title?
- What is the target audience and intended session length?
- What camera perspective will the game use?
- What is the intended server population?
- What is the intended minimum playable release?

## Character and progression
- Can players change between mercenary and traveller freely?
- Can a former knight return to royal service?
- Can players found or lead factions, companies or other organisations?

## Combat
- What are the stamina values, and are there other combat resources such as posture?
- How are neutral NPC attacks handled beyond the temporary mission-refusal example?
- What are weapon statistics, animation requirements, hit-detection rules, recovery windows and balance targets?

## Aura
- Can a character awaken aura only once?
- What are the aura regeneration rates and attack costs?
- How do knight and mercenary training methods differ, now that properties grow through use?
- How does a traveller discover aura without formal instruction?
- What are the awakening score threshold and weighting?
- What are aura property growth rates, maximum values and anti-grinding limits?
- What are mastery damage and cost modifiers?

## World and content
- How many kingdoms are planned?
- How many provinces and major settlements should each kingdom contain?
- What distinguishes each kingdom culturally and visually?
- What creatures exist, and how are they distributed?
- How are NPC wars and other world events started and resolved?
- Can world events permanently change the map or political state?
- How does travel work in practice, and what does it cost?
- Are voyages real-time, represented by a transition or shown through a short travel sequence?
- Can travel be interrupted by events?

## Missions, fame, morality and economy
- How are missions generated and unlocked?
- Which mission progress is persistent?
- How is fame earned and used, and does it decay?
- What actions affect morality, and how does morality influence available work?
- Is morality global, kingdom-specific or organisation-specific?
- What currencies and expenses exist?
- How are contracts paid, failed, abandoned or completed?
- What are the fame invitation thresholds and morality consequences?

## Multiplayer and live operation
- How are player groups and factions represented?
- How are player wars declared, joined and ended?
- How is cheating or exploit abuse handled?
- What data must be saved, and how are save failures handled?
- What is the intended update and live-event cadence?
- What are the server population, trading and party/group rules?
- How are PvP conflicts initiated or resolved?

## Presentation and accessibility
- What is the final art reference board and palette?
- What are the animation and visual-effects standards?
- What music and sound direction should each region have?
- What UI information must always be visible?
- What accessibility and device-specific options are required?
- What are the camera, performance and supported-device targets?

## Design risks to validate

| Risk | Validation question |
|---|---|
| Random aura awakening may feel unfair or encourage intentional losses | Is the eligibility score difficult to farm, and does a failed roll still feel like progress? |
| Character power may overpower player skill—or progression may feel meaningless | How much advantage should experience, physical development and aura provide? |
| Knight and mercenary paths may make traveller play inferior | What meaningful activities and rewards sustain independent players? |
| Persistent and temporary state may become inconsistent | Which mission progress is saved, and which NPC reactions reset on rejoin? |
| World and content scope may become unmanageable | What is the smallest complete release that expresses the game's identity? |
| Morality may feel arbitrary or punitive | How visible is the meter, and how clearly are its effects communicated? |
| Open PvP may disrupt exploration, training and missions | Are protection and loss limits sufficient, especially against groups? |
