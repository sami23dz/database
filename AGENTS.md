# Agent Instructions

## Current project context
The active project is a small standalone Roblox multiplayer Combat Testbed. Its only gameplay purpose is to develop and validate skill-based, grounded sword combat with real players. The world is intentionally minimal and may use a plain Roblox Baseplate.

Read [00 - Current Project/Combat Testbed Scope.md](00%20-%20Current%20Project/Combat%20Testbed%20Scope.md) first, then the relevant active system documents. The old Untitled Knight RPG documents are archived reference only; do not treat them as current implementation requirements.

## Authority and decisions
- The project owner is the final decision-maker for game design.
- Treat CONFIRMED as approved, PROPOSAL as unapproved, and TBD as unresolved.
- Never silently promote a proposal or TBD item into a confirmed requirement.
- Do not invent game rules, numerical values, lore, content, technical constraints or player-facing features to make a document appear complete.
- When information is missing, preserve the gap and ask a focused question or present clearly labelled options.
- If documents conflict, identify the conflict rather than choosing silently.

## Scope protection
- Keep work focused on combat and the minimum supporting systems needed to test combat: controls, camera, combat movement, animation, hit detection, multiplayer authority, combat feedback and testing.
- Do not add an open world, RPG progression, aura, quests, NPC societies, economy, life paths, lore campaigns or unrelated content.
- Use the simplest possible test environment. Do not spend time on map-building or decorative assets unless they materially improve combat testing.
- Do not expand the project into a general battleground game with unrelated modes or progression unless explicitly approved.

## Documentation workflow
1. Read the current scope and relevant source documents.
2. Identify whether the change concerns design, research, production or technical implementation.
3. Edit the existing source-of-truth document where possible; avoid duplication.
4. Preserve CONFIRMED / TBD / PROPOSAL distinctions.
5. Update the changelog for meaningful changes.
6. Check resulting files and links before reporting completion.

## Implementation workflow
- Work in small, testable combat milestones.
- Do not implement unresolved proposals without explicit approval.
- Validate on the target devices and with multiple real players.
- Treat client input as untrusted. Important combat outcomes must be validated by the server.
- Do not claim a Roblox API, platform capability or performance limit without checking current official documentation or testing.
- Separate design requirements from implementation choices.
- Do not claim a feature is tested unless it has actually been tested.

## References
- Record the source, link, relevant section, observation and intended use.
- Distinguish inspiration from requirements.
- Do not copy another game's distinctive content wholesale.

## Communication
- Be direct about uncertainty, contradictions, scope and risks.
- Report what changed, what remains unresolved and what needs owner approval.
- Do not fabricate tests, assets, research or completed work.
