# Autonomous carrier: line following and stopping in front of obstacles (Arduino)

**▶ Web demo:** https://valentin-auger-laboratoire.github.io/portfolio/demos/transporteur-autonome/
My 2022 program replayed in a simulation, next to a corrected version.

![Bench test of the setup](images/06-essai-sur-table.gif)

## Context
End-of-year project in my **first year of STI2D** (French technology high-school track, May 2022, about 36 hours), on the theme "assisting people". The brief: a small autonomous carrier delivers supplies in a hospital. It **follows a black line on the floor**, **stops in front of an obstacle** and **signals it with a red LED**.

This repository contains my Arduino code (intermediate steps and final program), the SolidWorks support part, the block diagrams and photos of the wiring.

## Architecture

![Information chain and energy chain](images/01-chaine-information-energie.png)

| Function | Chosen component | Why (and rejected alternative) |
|---|---|---|
| Follow the line | 2 infrared sensors with digital output (black = HIGH) | Simple to read with `digitalRead`, cheap. The RC-output QTR optical sensor requires measuring a discharge time. |
| Detect an obstacle | Grove ultrasonic ranger (2 to 500 cm) | It stops the robot **before** contact. A bump sensor only reacts once the obstacle has been hit. |
| Process | Arduino Uno + motor shield + Grove shield | Easy to program, enough inputs/outputs. |
| Drive | 2 yellow "TT" gear motors (3 to 12 V) | Enough torque for a wheel and the right size. A micro motor was too weak, a stepper needlessly complex. |
| Power | 9 V battery for testing (a 5 V, 2 A USB power bank was planned) | — |
| Signal | Red LED | — |

## Algorithm

![Flowchart](images/02-algorigramme.png)

## The code, step by step
I built the program in pieces, each tested separately before being combined:

| Folder | Role |
|---|---|
| [`code/premiere_version_hcsr04`](code/premiere_version_hcsr04) | First version with an HC-SR04 (TRIG/ECHO pins) and different motor wiring: the robot spins on the spot when an obstacle is closer than 20 cm. |
| [`code/detection_obstacle_led`](code/detection_obstacle_led) | Grove ultrasonic sensor only: the LED lights up at 15 cm or less. |
| [`code/suivi_de_ligne`](code/suivi_de_ligne) | Line following only, with two sensors: black on the left → turn left, black on the right → turn right, otherwise straight ahead. |
| [`code/programme_final`](code/programme_final) | Both combined: line following, and at 15 cm or less, the motors stop and the LED stays on for 5 s. |

One detail of the final program: the motors are rated for about 5 V, but the battery is 9 V. The maximum PWM value is therefore capped at `5 × 255 / 9 ≈ 141`, which gives roughly 5 V on average across the motors.

## Wiring

![Wiring diagram](images/00-schema-cablage.svg)

The pin-by-pin mapping is in [`docs/brochage.md`](docs/brochage.md).

| | | |
|---|---|---|
| ![Wiring 1](images/03-cablage-1.jpg) | ![Wiring 2](images/04-cablage-2.jpg) | ![Wiring 3](images/05-cablage-3.jpg) |

The part [`cao/support_principal.SLDPRT`](cao/support_principal.SLDPRT) is the support I designed in SolidWorks to carry the board and the sensors.

## Result
The setup was tested on a table, with the motors lying next to the board (see the animation at the top of the page): the motors run, and I bring my hand close to the ultrasonic sensor to trigger the stop and the LED.

## 2026 review: limitations and what I would do differently
I re-read this code four years later. I am leaving it as it was in 2022, but here is what I see in it today:

1. **The loop is blocking.** `delay(150)` on every pass, and `delay(5000)` when stopped: during that time, the line sensors are not read. At real speed, the robot can overshoot the line between two readings. The first version also had a `delay(500)` on every measurement. I would replace all of this with a non-blocking `millis()` loop.
2. **It restarts before looking.** After the 5 s stop, the next pass starts with line following: the motors restart *before* the new distance reading. If the obstacle is still there, the robot moves forward for a moment and then stops again. It should measure first, then decide.
3. **No echo = 0 cm.** When the sensor gets no echo (nothing in front, or an absorbing target), the reading is 0 (`pulseIn` timing out in the first version, and the same with the Grove library), and 0 is treated as an obstacle. In the first version, the robot then starts spinning. That is a safe default, but "close obstacle" and "invalid reading" should be told apart.
4. **The LED does not blink.** The brief asked for a *blinking* LED, whereas the program keeps it on. A non-blocking blink (based on `millis()`) fixes this at the same time as point 1.
5. **Lost line.** If both sensors see white, the robot keeps going straight instead of searching for the line. A small state machine (FOLLOW → OBSTACLE → SEARCH) would be more robust. With `LOW_SPEED = 0`, every turn also stops one wheel completely, which makes the driving jerky.
6. **A pin to check.** On the Arduino Motor Shield R3, pin D8 is also the channel B brake, yet the program reads a line sensor on it. The sensor should be moved to a free pin.
7. **The power supply is inconsistent.** The diagram plans a 5 V USB power bank, while the tests and the PWM calculation use a 9 V battery. One should be chosen and the real voltage measured: a 9 V battery that runs down also reduces the speed.
8. **Details.** The test `valeur_en_cm <= 10000000000000000` is useless, and some comments no longer match the code ("strictly less than" for a `<=`, "less than 30 cm").

## What the project taught me
- splitting a system into an **information chain** and an **energy chain** before choosing the components;
- comparing solutions against criteria (programming, cost, range, torque);
- developing **in testable steps** before integrating;
- and, in hindsight: an embedded loop should never stay blocked.

## Repository layout
```
code/       4 Arduino sketches (.ino), as they were in 2022
cao/        main support (SolidWorks)
docs/       brochage.md: pin, component, role
images/     wiring diagram (SVG), chains, flowchart, wiring photos, test animation
```
The Arduino libraries used (Grove `Ultrasonic`) are not included: they are installed with the Arduino IDE's library manager.
