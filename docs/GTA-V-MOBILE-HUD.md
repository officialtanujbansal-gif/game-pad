# GTA V Mobile Shooter HUD

The GTA V presets are designed for a phone used as a multi-touch keyboard/mouse surface while GTA V runs on the Windows PC. They emit Windows keyboard and mouse input through the existing PC receiver. They are not Xbox-controller layouts.

## Choose a preset

| Preset | Best use | Main controls |
|---|---|---|
| GTA V — Mobile Combat | On-foot exploration and gunfights | WASD movement, drag camera, hold RMB aim, hold LMB fire, cover, sprint, weapon wheel, reload, quick weapon slots |
| GTA V — Cars / Bikes / Boats | Ground vehicles and drive-by combat | WASD throttle/brake/steer, RMB/LMB drive-by, handbrake, horn, headlights, radio wheel, look-back, bike lean |
| GTA V — Aircraft / Submersible | Planes, helicopters and underwater vehicles | WASD throttle/yaw, numpad pitch/roll/targeting, mouse flight control, weapon fire, landing gear, hook/VTOL, submarine ascend/descend |
| GTA V — Parachute / Skydiving | Parachute flight | WASD canopy steering, LMB or F deploy, F detach, Q/E canopy brakes, Shift precision control, X smoke |

The top-center vehicle/gamepad icon cycles between the four GTA presets. The Layout menu can also select each preset directly.

## Default PC bindings used

### On foot / combat

- WASD: move.
- Drag the center surface: move the PC mouse/camera.
- Hold RMB: aim / lock-on.
- Hold LMB: fire.
- Shift: sprint.
- Q: cover.
- Ctrl: stealth mode.
- Hold Tab: weapon wheel.
- 1–9: direct weapon category shortcuts.
- R: reload.
- G: grenade / sticky bomb.
- Space: jump / climb.
- F: enter a vehicle.
- E: contextual action.
- Hold Alt: character wheel.
- Caps Lock: special ability.
- Up Arrow: phone.
- M: interaction menu.
- V: camera view; C: look behind; Esc: pause.

### Cars / bikes / boats

- WASD: throttle, brake and steering.
- Hold RMB / LMB: aim and fire drive-by weapons.
- Space: handbrake.
- E: horn.
- F: exit vehicle.
- H: headlights / vehicle lights.
- Q: radio station selector.
- C: look behind; V: camera.
- Shift / Ctrl: bike lean forward / backward.
- Caps Lock: bicycle sprint; Q: bicycle front brake (bicycle context).

### Aircraft / submersible

- WASD: throttle and yaw.
- Numpad 8 / 5: aircraft pitch forward / back.
- Numpad 4 / 6: roll left / right.
- Numpad 7 / 9: aircraft target left / right.
- Hold LMB while dragging the look surface: aircraft mouse-control mode.
- Space: aircraft weapon fire.
- G: landing gear; E: grappling hook / VTOL mode; Insert: weapon camera.
- Submersible: Shift / Ctrl ascend / descend; numpad keys control pitch and turning.

### Parachute

- WASD: canopy pitch and steering.
- LMB or F: deploy.
- F: detach after deployment.
- Q / E: left / right canopy brakes.
- Shift: precision control.
- X: smoke.

These are the common PC defaults. GTA V allows most keyboard controls to be rebound, so a customized in-game key map must be changed back to these keys or the mobile layout will send the wrong action.

## Failure checks before playing

| Failure mode | Symptom | Check / remedy |
|---|---|---|
| Wrong output mode | Buttons show on the phone, but GTA ignores them | Select a GTA preset; these presets require the PC receiver's **keyboard/mouse (KBM)** capability, not virtual gamepad-only output |
| PC receiver missing | Status reports no keyboard/mouse output | Start the OmniSync Windows receiver and pair again |
| Game does not have focus | Input appears in another window or nowhere | Click GTA V, leave menus/overlays that capture input, then test again |
| Different in-game bindings | Some controls work, others do not | Restore GTA V's default PC keyboard bindings or rebind the game to the keys listed above |
| Aircraft keys do nothing | Pitch/roll/target controls fail | These controls use the numeric keypad. Use a physical numpad or rebind the aircraft controls in GTA V and update the corresponding layout keys |
| Aim/fire conflict | Firing interrupts aiming or camera movement | Use separate touches: left thumb for movement, right thumb/index for camera, and another finger for aim or fire. Test multi-touch support in the phone browser |
| Stuck key / mouse button | Character keeps moving or firing after a touch ends | Release all touches, reconnect the phone, and use the PC receiver's reset/reconnect control. Pointer cancellation and disconnect paths should release held inputs |
| Small or clipped buttons | Controls are hard to reach | Rotate the phone to landscape. Use Edit Layout to move/resize the controls; changes are saved on the phone |
| Elevated game ignores input | Receiver reports connected but GTA does not react | Run GTA V and the receiver at the same Windows privilege level; Windows can block synthetic input across integrity levels |
| Camera too fast / too slow | Aiming overshoots or turns too slowly | Adjust the mobile look-speed setting and GTA V's mouse sensitivity separately |

## Connection paths

The React controller used by relay mode and the embedded standalone HTML controller used by direct-LAN mode both contain the GTA presets. The embedded HTML is also the source used by the server to generate the Python receiver's controller payload.

The static Python receiver and the server-generated Python receiver include the additional Alt, Caps Lock, Insert and numpad key codes used by these layouts.

## Practical test sequence

1. Pair the phone and verify that the connection status reports keyboard/mouse output.
2. Open GTA V and test one key at a time: WASD, Shift, Q, Space, RMB and LMB.
3. Test simultaneous movement + camera drag + aim/fire with three separate fingers.
4. Enter a vehicle and test WASD, Space, E, H, F and drive-by aim/fire.
5. Test aircraft numpad controls and parachute deploy/brakes separately.
6. Only then resize or reposition controls to taste.

## References

- [Rockstar Games: Tailoring settings and controls in GTAV PC](https://www.rockstargames.com/newswire/article/51974aa3a724o2/rockstar-game-tips-tailoring-settings-and-controls-in)
- [GTA V PC keyboard controls, including vehicles, aircraft, submersibles and parachutes](https://www.gta.cz/eng/gta5/article/gta-v-keyboard-controls/)
- [GTA V controls reference](https://thegta.wiki/wiki/controls-for-gta-v/)
