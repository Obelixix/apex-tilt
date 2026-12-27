# Apex Tilt

A landscape mobile steering-wheel racing game powered by 3D rotation-matrix phone tilt calibration (ported from [tiltfall](https://github.com/Obelixix/tiltfall)).

**Play online:** https://obelixix.github.io/apex-tilt/

## Features

- **Steering-Wheel Tilt Controls:** Hold your phone in landscape mode and turn it like a steering wheel. Reuses Tiltfall's W3C 3D rotation matrix calibration (`atan2` around the screen normal), gravity-vector roll fallback, One Euro adaptive filter, and smooth deadzone toe curve.
- **One-Tap Re-centering:** Tap **◎ Center** anytime mid-race (or press `R` on desktop) to immediately re-center your steering wheel.
- **Multi-Touch Pedals:** Bottom-right **GAS** pedal and bottom-left **BRAKE** pedal with live LED feedback, spring depress animation, and haptic ticks.
- **Intuitive Vehicle Tilt:** Car chassis banks/rolls into corners, cabin shifts for depth, brake lights flare crimson under braking, exhaust flames flicker under gas, and the horizon subtly tilts with your steering.
- **3 Circuits & 9 AI Rivals:** Race 3 laps on **Coastal Run**, **Redline Canyon**, and **Midnight Loop** with 6-speed gear shifts, drift smoke, off-road dust/rumble, and saved best times in `localStorage`.
- **Procedural Web Audio:** Engine synth mapped to RPM and gears, tire screech, off-road rumble, countdown tones, and lap/finish chimes.
- **Desktop Fallback:** Steer with `A`/`D` or `←`/`→` (or drag on screen), Gas with `W`/`↑`, Brake with `S`/`↓`/`Space`, Pause with `P`/`Esc`.

## Playing on Your Phone

1. Open [https://obelixix.github.io/apex-tilt/](https://obelixix.github.io/apex-tilt/) in Safari (iOS) or Chrome (Android).
2. Rotate your phone to **landscape mode**.
3. Tap **Enable Tilt Sensor** (iOS requires a tap to grant motion sensor access).
4. Hold your phone comfortably like a steering wheel and tap **Set Neutral**.
5. Tap **Start Race**, press the right pedal for **GAS**, left pedal for **BRAKE**, and steer!

## Local Development

It's a single self-contained `index.html` file with zero external dependencies (note that mobile tilt sensors require HTTPS).
