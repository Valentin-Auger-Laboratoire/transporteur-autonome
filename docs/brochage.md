# Pin mapping

This pin mapping is derived from the code (2022). The left or right side of each motor comes from the turn functions: `g()` (turn left) stops channel B, so **B = left motor** and **A = right motor**.

## Final program (`code/programme_final`)

| Pin | Component | Role | In the code |
|---|---|---|---|
| D2 | Red LED (+ resistor) | Obstacle signal (on at ≤ 15 cm) | `ledR = 2` |
| D3 | Motor shield, channel A | PWM, right motor speed (0 to 141) | `speedA = 3` |
| D4 | Right IR line sensor | Digital input, HIGH = black | `in3 = 4` |
| D6 | Grove ultrasonic ranger (SIG) | Distance measurement (single wire, transmit and receive) | `Ultrasonic ultrasonic(6)` |
| D8 | Left IR line sensor | Digital input, HIGH = black. ⚠️ On the Arduino Motor Shield R3, D8 is also the channel B brake | `in2 = 8` |
| D11 | Motor shield, channel B | PWM, left motor speed (0 to 141) | `speedB = 11` |
| D12 | Motor shield, channel A | Right motor direction (HIGH = forward) | `directionA = 12` |
| D13 | Motor shield, channel B | Left motor direction (HIGH = forward) | `directionB = 13` |
| VIN / terminal block | 9 V battery | Motor power (PWM capped at 5/9) | `input_voltage = 9` |

Constants: `MAX_SPEED = 5 × 255 / 9 = 141`, `LOW_SPEED = 0`. Obstacle threshold: 15 cm. Stop: 5 s. Loop period: about 150 ms, plus the measurement time.

### Logic

| Left sensor (D8) | Right sensor (D4) | Action | Motor A (right) | Motor B (left) |
|---|---|---|---|---|
| black | white | turn left `g()` | 141 | 0 |
| white | black | turn right `d()` | 0 | 141 |
| white | white | straight ahead `av()` | 141 | 141 |
| black | black | straight ahead `av()` | 141 | 141 |
| *distance ≤ 15 cm* | | stop for 5 s + LED on | 0 | 0 |

## First version (`code/premiere_version_hcsr04`)

| Pin | Component | Role |
|---|---|---|
| D2 | HC-SR04 TRIG | 10 µs pulse |
| D3 | HC-SR04 ECHO | Echo duration (`pulseIn`, max timeout 25 ms) |
| D12, D8 | H-bridge, motor 1 | Direction |
| D11 | H-bridge, motor 1 | PWM |
| D7, D4 | H-bridge, motor 2 | Direction |
| D5 | H-bridge, motor 2 | PWM |

Logic: closer than 200 mm, motor 1 runs forward and motor 2 backward, so the robot pivots. Otherwise, both motors turn in the same direction. No LED and no line following.
