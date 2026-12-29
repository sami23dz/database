# Player Controls & Input System

**Status:** Active specification for the Combat Testbed.  
**Platforms:** Mobile and PC are the intended initial targets; exact release requirements remain subject to testing.

## 1. Goals
- Make combat inputs responsive and understandable.
- Support simultaneous movement, camera and combat inputs.
- Keep physical input separate from gameplay rules.
- Avoid gestures that require excessive precision during a fight.
- Ensure the server validates gameplay-critical outcomes.

## 2. Shared input model

Physical inputs map to named gameplay actions. Combat systems decide whether an action is currently legal; the input layer must not invent substitute actions.

```
Touch / keyboard / mouse
          |
     Input mapping
          |
   Named gameplay action
          |
 Movement / combat systems
          |
 Server-authoritative outcome
```

## 3. Platform input direction

### Mobile
- Landscape orientation is the current intended layout.
- Use a movement joystick on the left.
- Use a camera touch area on the right, excluding interactive controls.
- Camera, movement and action inputs must be independently trackable.
- Use a dedicated basic attack button for M1.
- Use separate action buttons for any approved defensive or learned-technique actions.

### PC
- WASD movement and mouse camera are the current intended defaults.
- Left mouse button requests the basic M1 attack.
- Other combat actions use separate configurable bindings.
- Exact bindings beyond M1 are TBD and must be approved before being treated as final.

## 4. Basic attack input

**CONFIRMED DIRECTION**
- Mobile: one dedicated attack button requests a basic M1 attack.
- PC: left mouse button requests a basic M1 attack.
- One press requests one attack input. The combat system determines whether it advances a chain, is buffered, or is rejected.
- The input layer does not decide which animation, hit or damage result occurs.

**TBD**
- Whether holding the attack button repeats attacks.
- Input buffering and debounce behaviour.
- Whether the attack button changes function in specific combat states.

## 5. Learned techniques and defence

Learned techniques, block, parry, dodge and other actions should have distinct named inputs. Their exact control layout, hold/tap semantics and bindings remain TBD until the corresponding combat mechanics are approved.

Do not recreate the retired directional attack gesture or random-attack button unless the owner explicitly requests reconsideration.

## 6. Input ownership and interruption

- Each active touch is tracked independently.
- A touch beginning on an interactive control belongs to that control until release or cancellation.
- A camera gesture cannot silently become an attack or vice versa.
- Releasing one finger must not cancel unrelated active inputs.
- Cancelled gestures must not become successful taps.
- Focus loss, character removal, defeat, respawn and disconnection must safely clear held inputs.
- Menus must prevent inappropriate gameplay input from leaking through.

## 7. Technical requirements
- Shared action definitions across supported devices.
- Platform-specific input handling remains separate from combat rules.
- No duplicate attack requests from one press unless repeat behaviour is explicitly designed.
- Server validates attack legality, hit results, damage and authoritative state changes.
- Client prediction may be used for responsiveness but cannot decide authoritative outcomes.

## 8. Acceptance tests
- [ ] Mobile M1 button reliably requests one basic attack per press.
- [ ] PC left mouse button reliably requests one basic attack per press.
- [ ] Movement, camera and attack can be used simultaneously.
- [ ] Touch ownership and cancellation behave correctly.
- [ ] Held inputs clear safely after interruption or character state changes.
- [ ] Invalid requests do not trigger unintended fallback actions.
- [ ] Client input cannot authoritatively determine hits or damage.
- [ ] Controls remain usable on the supported device sizes and aspect ratios.

## 9. Retired input design

The earlier directional attack gesture (drag directions for slashes, thrust on tap, and an optional random-attack button) is no longer the active design. It was judged too awkward and imprecise in practical use. The current direction is a conventional M1 input with techniques handled separately by the combat system.
