# Player Controls & Input System

**Status:** APPROVED FOR IMPLEMENTATION  
**Scope:** Initial playable release — mobile and PC  
**Controller:** Deferred until after initial release

This document is the source of truth for the initial player control scheme. It defines how physical inputs are presented, interpreted and routed into gameplay actions.

## 1. Goals
- Responsive, readable controls for a third-person action RPG.
- Mobile touch controls are the primary design target; PC remains fully supported.
- Gameplay actions are independent of the physical input device.
- Movement, camera and combat inputs can operate simultaneously.
- Prevent accidental actions and ambiguous touch ownership.
- Support practical customisation.
- Validate gameplay-critical actions on the server.

## 2. Platform scope

### Mobile
- Landscape orientation only.
- Touchscreen controls.
- Floating movement joystick following familiar Roblox mobile joystick behaviour.
- Camera rotation by dragging the right half of the screen, except when a touch begins on an interactive UI control.
- A camera drag retains ownership until that finger is released, even if it crosses the screen centre.
- Independent multi-touch for movement, camera and action controls.

### PC
- Keyboard and mouse.
- Mouse movement controls the camera.
- PC inputs map to the same gameplay actions as mobile.

### Deferred controller support
Controller support is not required for the initial release. The shared action architecture must allow controller mappings to be added later without rewriting gameplay systems.

## 3. Shared input architecture

All physical inputs resolve into named gameplay actions.

    Physical input (touch / keyboard / mouse / future controller)
                             |
                       Input mapping
                             |
                      Gameplay actions
                             |
           Character / combat / interaction systems

Device-specific code detects presses, releases, movement and gestures. The mapping layer converts them into named actions and parameters. Gameplay systems determine whether actions are legal. The server validates gameplay-critical requests and authoritative outcomes.

## 4. Player action catalogue

The control system must support these action categories. Their gameplay effects are defined in their respective system documents.

### Movement and view
- Move
- Walk / normal run / sprint activation or mode selection, according to movement rules
- Rotate camera
- Jump
- Dodge
- Toggle or activate lock-on
- Switch lock-on target

### Combat
- Directional attack: left slash, right slash, overhead/downward slash, rising cut
- Thrust (tap on directional attack control)
- Heavy attack
- Block (hold)
- Parry (tap)
- Future weapon-specific actions through the shared action architecture

### World interaction
- Interact with the current target
- Contextual interaction options
- Confirm / cancel in menus
- Open / close gameplay menus

This catalogue defines input scope, not the full gameplay effects, damage, stamina costs or timing of every action.

## 5. Mobile control layout

### Overall layout
- Left side: floating movement joystick.
- Right side: camera touch area, excluding interactive UI controls.
- Right side: combat and action buttons.
- Landscape, two-thumb layout.
- Controls must remain readable and reachable without obscuring important gameplay information.

### Floating movement joystick
- Roblox-style floating joystick, not a permanently fixed joystick.
- Appears/anchors relative to the initial touch in its designated movement region.
- Tracks its movement finger independently from camera and action fingers.
- Releasing the finger ends movement input and returns the joystick to its inactive state.
- Must not steal a touch already assigned to another UI control.

### Camera touch area
- A drag beginning on the right half of the screen rotates the camera unless it begins on a registered interactive UI control.
- The initiating finger owns the camera gesture until release.
- Crossing the screen centre does not transfer or cancel camera ownership.
- Camera input coexists with movement and other independent touch inputs.
- Camera sensitivity and inversion are configurable.

### Touch ownership
- Interactive controls take priority over the general camera area when a touch begins inside their hit region.
- Once assigned, a finger remains owned by that control until release or cancellation.
- A finger cannot silently change from one control to another mid-gesture.
- A touch beginning outside a UI control must not activate it merely by crossing over it.
- Track each active touch independently by touch identifier.

## 6. Directional attack control

### Design references
The approved visual references belong in:
- 02 - Design & Reference/Controls/Directional Attack Button.png
- 02 - Design & Reference/Controls/Standard Button.png
- 02 - Design & Reference/Controls/Random Attack Button.png

The images are visual references. Behavioural rules in this document take precedence if an image appears to imply an unapproved gameplay rule.

### Structure
- Circular outer button area.
- Smaller draggable inner circle.
- Four fixed directional arrow controls: up, down, left and right.
- Arrows are independently tappable.
- The inner circle visually communicates idle, pressed and directional-selection states.
- The inner circle automatically returns to centre after the gesture ends.

### Gesture mapping

| Input | Action |
|---|---|
| Drag left past threshold | Left slash |
| Drag right past threshold | Right slash |
| Drag down past threshold | Overhead/downward slash |
| Drag up past threshold | Rising cut |
| Tap inner control without directional drag | Thrust |
| Tap left arrow | Left slash |
| Tap right arrow | Right slash |
| Tap down arrow | Overhead/downward slash |
| Tap up arrow | Rising cut |

The rising cut is intended to launch an opponent into the air. Its combat properties belong in Combat Design.

### Activation and lifecycle
1. A touch beginning on the control is captured by it.
2. Record the initiating touch identifier and starting position.
3. Small movement within tap tolerance does not select a direction.
4. Once movement passes the directional activation threshold, request the selected attack immediately. The player does not need to release first.
5. Only one attack request is generated per gesture.
6. Further movement during that gesture cannot generate another attack.
7. On release or cancellation, the inner circle returns to centre and gesture state resets.
8. A tap ending within tap tolerance requests thrust.
9. Tapping a fixed arrow requests its mapped attack without dragging the inner circle.

Activation threshold and tap tolerance must be configurable internal parameters and tuned through testing. Player-facing adjustment of directional sensitivity/threshold is included in control settings.

### Conflicts
- A directional attack gesture owns its initiating finger and cannot also rotate the camera.
- Other fingers can independently control movement and camera.
- The attack control cannot block unrelated fingers from using other controls.
- If gameplay state prevents the requested attack, the relevant gameplay system rejects it cleanly; the input layer must not substitute another action.

### Future camera enhancement
A future idea is to let the directional attack control area also contribute to camera rotation, addressing limited camera space while attacking. This is not part of the initial implementation. Investigate and design it separately to avoid conflicts between attack selection and camera gestures.

## 7. Other mobile buttons

### Standard button
Visual reference: Standard Button.png.
- Reusable visual and interaction component for ordinary action buttons.
- Supports common states: idle, pressed, disabled and cooldown presentation where relevant.
- Cooldown presentation is not automatically applied to every button; the action configures it where needed.
- Must provide clear pressed feedback and accessible touch targets.

### Dedicated action buttons
Initial actions include dodge, jump, block, parry, heavy attack, interact and lock-on. Buttons appear according to context and final HUD layout.
- Block is a hold action.
- Parry is a tap action.
- Other semantics follow their gameplay system rules.

### Optional random attack button
Visual reference: Random Attack Button.png.
- Optional alternative for players who prefer a simpler attack input.
- Tapping requests one randomly selected valid basic directional attack from the available set.
- It does not replace the directional attack control as the default.
- One press produces one selection.
- It cannot select an unavailable or currently invalid attack.
- It does not bypass combat restrictions, timing, cooldowns or server validation.
- The chosen attack uses the normal combat action pipeline.
- Availability is controlled through settings.

## 8. PC keyboard and mouse mapping

These are the approved default bindings. Rebinding is supported.

| Action | Default input |
|---|---|
| Move | W / A / S / D |
| Camera | Mouse movement |
| Sprint | Left Shift |
| Jump | Space |
| Dodge | Left Ctrl |
| Block | Right mouse button (hold) |
| Parry | F |
| Interact | E |
| Lock-on | Tab |
| Directional attack | Left mouse button + directional mouse movement |
| Heavy attack | R |
| Switch lock-on target | Mouse wheel |

The directional mouse gesture uses the same four-direction mapping as mobile. A click without directional movement requests thrust. Mouse gesture threshold and pointer capture behaviour are tuned during implementation/testing.

Preserve the confirmed sprint/heavy interaction: while actively sprinting, pressing the normal heavy-attack button automatically requests the sprint-specific heavy attack. A Settings option may separate this onto its own button. Input only sends the request; movement and combat systems determine whether the sprint condition is satisfied.

## 9. Input states, priority and conflicts

Distinguish:
- Pressed / began
- Held / continued
- Released / ended
- Tapped
- Directional gesture
- Cancelled / interrupted

Rules:
- Hold actions remain active only while their owning input is held.
- Tap actions fire once per completed tap.
- A cancelled gesture is not interpreted as a successful tap.
- A gesture that has produced an action cannot produce another before reset.
- UI interactions take priority over camera gestures when a touch begins inside an interactive UI hit region.
- Gameplay state restrictions are resolved by gameplay systems, not by silently remapping an input.
- Menus and modal UI prevent inappropriate gameplay input from leaking through.
- Focus loss, character removal, defeat, respawn and disconnection safely clear held/captured inputs.
- When actions are requested together, relevant gameplay systems resolve compatibility and priority. The input layer must preserve distinct requests rather than arbitrarily dropping unrelated inputs.

## 10. Multi-touch and simultaneous inputs

Mobile must support simultaneous independent inputs, including:
- Move + camera rotation.
- Move + directional attack.
- Move + camera rotation + attack.
- Hold block while moving or rotating, subject to gameplay rules.
- Other valid combinations of independent controls.

Each finger is tracked independently. Releasing or cancelling one finger must not cancel another. The system must not assume a fixed order in which fingers are placed down or lifted.

## 11. Settings and accessibility

### Mobile
- Button size.
- Button opacity.
- Button position/layout.
- Camera sensitivity.
- Camera inversion.
- Directional attack sensitivity / activation threshold.
- Optional random attack button.
- Sprint input preference where supported by movement design.
- Separate sprint-heavy-attack button option.

### PC
- Full keyboard and mouse rebinding.
- Mouse camera sensitivity.
- Camera inversion.
- Directional attack gesture sensitivity.
- Separate sprint-heavy-attack button option.

Settings show current bindings and detect conflicts during rebinding. Defaults can be restored.

## 12. Technical requirements
- One shared action model for mobile and PC.
- Platform-specific input handling remains separate from gameplay rules.
- Track touch identifiers and pointer ownership correctly.
- Support independent simultaneous touch inputs.
- Use configurable gesture thresholds.
- Prevent duplicate actions from a single gesture.
- Handle cancellation and focus loss without leaving held actions stuck.
- Prevent UI input from unintentionally reaching gameplay.
- Keep input mapping data structured and maintainable.
- Validate gameplay-critical action requests on the server.
- Never trust the client to decide hit results, damage, target validity, attack legality or authoritative state changes.
- Client prediction and responsive feedback may be used where appropriate, but the server remains authoritative for multiplayer outcomes.
- Keep architecture extensible for future controller support.

## 13. Testing and acceptance criteria

### Mobile
- [ ] Landscape-only presentation is correct.
- [ ] Floating joystick behaves as specified.
- [ ] Camera rotates from the right-side touch area.
- [ ] UI touches do not accidentally rotate the camera.
- [ ] Camera finger ownership persists across the screen centre.
- [ ] Movement and camera work simultaneously.
- [ ] Movement, camera and attack work simultaneously.
- [ ] Each directional drag triggers the correct attack immediately after crossing threshold.
- [ ] A simple tap requests thrust.
- [ ] Each fixed arrow triggers the correct attack.
- [ ] A single gesture never produces duplicate attacks.
- [ ] Inner circle returns to centre after release or cancellation.
- [ ] Releasing one finger does not cancel another active input.
- [ ] Interrupted gestures do not become accidental taps.
- [ ] Buttons remain usable/readable across supported screen sizes and aspect ratios.

### PC
- [ ] Every default binding invokes the intended action.
- [ ] Mouse camera movement is responsive and configurable.
- [ ] Directional mouse gestures match mobile mapping.
- [ ] A click without directional movement requests thrust.
- [ ] Keyboard/mouse inputs can be rebound.
- [ ] Simultaneous keyboard and mouse actions work as intended.
- [ ] Focus loss and menu transitions clear held inputs safely.

### Shared and multiplayer
- [ ] Both platforms produce the same gameplay action requests.
- [ ] Invalid actions are rejected without unintended fallback actions.
- [ ] Client input cannot authoritatively determine hits or damage.
- [ ] Network delay, repeated requests and interrupted inputs do not cause duplicate or stuck actions.
- [ ] Future controller support can be added through mappings without rewriting gameplay systems.

## 14. Implementation order
1. Shared action definitions and input routing.
2. PC keyboard/mouse mapping and camera pointer handling.
3. Mobile floating joystick and independent touch tracking.
4. Mobile camera touch area and touch ownership.
5. Directional attack control, thresholds, arrow taps and snap-back.
6. Standard reusable button component and dedicated action bindings.
7. Optional random attack setting and button.
8. Rebinding/customisation settings.
9. Multiplayer validation integration.
10. Acceptance testing on mobile and PC.

Do not move to the Camera System checklist item until this input system is implemented and passes its acceptance criteria. Camera rotation input handling required here is in scope; broader camera follow logic and camera design belong to the Camera System document.

## 15. Approved decisions
- Mobile and PC are supported in the initial playable release.
- Mobile is landscape-only.
- Controller support is deferred.
- Mobile uses a Roblox-style floating movement joystick.
- Camera rotation begins from the right half of the screen outside interactive UI.
- A camera drag retains ownership until release, even across the screen centre.
- Independent multi-touch is required.
- Directional attack control uses a draggable inner circle and four fixed directional arrows.
- Directional attacks trigger immediately after crossing the activation threshold.
- A tap without directional movement requests thrust.
- The inner circle snaps back to centre.
- One gesture generates at most one attack.
- The standard button is reusable.
- The random attack button is an optional alternative.
- The proposed PC default bindings are approved.
- The future attack-control-as-camera-space idea is recorded but excluded from initial implementation.
