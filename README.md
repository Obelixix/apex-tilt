# Apex Tilt

A landscape first-person cockpit highway traffic racer powered by 3D rotation-matrix phone tilt calibration (ported from [tiltfall](https://github.com/Obelixix/tiltfall)).

**Play online:** https://obelixix.github.io/apex-tilt/

## Features

- **First-Person Cockpit View:** Matte dashboard, angled A-pillars, rearview mirror, sculpted hood, rotating 3-spoke `APEX` steering wheel synced live to your tilt, and a built-in digital instrument cluster (`KM/H`, gear, RPM bar).
- **Steering-Wheel Tilt Controls:** Hold your phone in landscape mode and turn it like a steering wheel. Reuses Tiltfall's W3C 3D rotation matrix calibration (`atan2` around the screen normal), gravity-vector roll fallback, One Euro adaptive filter, and smooth deadzone toe curve.
- **Seamless Endless Scenic Roads:** Continuously transitions across **Coastal Freeway**, **Hilltop Town** (with buildings & oncoming traffic), **Alpine Pass**, and **Night Expressway**.
- **Collision & Near-Miss Mechanics:** Weaving close past traffic triggers **Near Miss!** streak bonuses. Colliding triggers hitstop, camera shake, sparks, **spiderweb windshield cracks**, crunch audio, and one-tap **Instant Restart**.
- **Multi-Touch Pedals:** Bottom-right **GAS** pedal and bottom-left **BRAKE** pedal with LED feedback and spring animation.
- **Clean Minimal UI:** Just distance, zone name, **◎ Center**, mute, and pause at the top—speed and steering live right in the car interior.
- **Desktop Fallback:** Steer with `A`/`D` or `←`/`→` (or drag on the windshield), Gas with `W`/`↑`, Brake with `S`/`↓`/`Space`, Re-center / Restart with `R`, Pause with `P`/`Esc`.

## Playing on Your Phone

1. Open [https://obelixix.github.io/apex-tilt/](https://obelixix.github.io/apex-tilt/) in Safari (iOS) or Chrome (Android).
2. Rotate your phone to **landscape mode**.
3. Tap **Enable Tilt Sensor** (iOS requires a tap to grant motion sensor access).
4. Hold your phone comfortably like a steering wheel and tap **Set Neutral**.
5. Tap **Drive**, use the right pedal for **GAS**, left pedal for **BRAKE**, and weave through traffic!
