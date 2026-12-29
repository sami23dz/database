# Village Prototype Plan

Build in order; each step should be playable before the next starts. This is a prototype checklist, not an approval of unresolved control or implementation proposals.

- [ ] 1. **Setup:** flat test area, player character, basic mobile HUD (health, stamina, attack, block, dodge).
- [ ] 2. **Attacks:** implement and test the approved direction-selection input on a dummy. The current drag-to-select-four-directions method remains a **PROPOSAL** until approved. Server-side validation of hit outcomes is a technical requirement to design and verify, not a completed implementation claim.
- [ ] 3. **Defense:** block, parry, dodge and stamina, following approved mechanics.
- [ ] 4. **Downed state:** drop at 0 health; finish, or get up after 30 seconds.
- [ ] 5. **Training guard:** simple enemy that attacks, to practise defending.
- [ ] 6. **Tutorial:** get the wooden sword, learn attacking and defending.
- [ ] 7. **Head guard spar:** tougher guard; beating him makes you a "capable fighter".
- [ ] 8. **Saving:** sword, tutorial progress and title persist after rejoining.

**Done when:** a new player can join on a phone, finish the tutorial, beat the head guard, rejoin and still have the intended progress.

**Left out for now:** missions, money, fame, aura and real sword upgrades.

Companion documents:
- [Game Overview](../01%20-%20Game%20Plan/Game%20Overview.md)
- [Combat Design](../04%20-%20Systems/Combat/Combat%20Design.md)
