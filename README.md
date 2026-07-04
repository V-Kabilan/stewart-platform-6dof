# Stewart Platform — 6-DOF Parallel Manipulator

A 6-degree-of-freedom Stewart platform built using six MG90S micro servo motors and an Arduino Uno, designed to demonstrate parallel manipulator kinematics as a low-cost, functional prototype for educational and experimental purposes.

## Objective

Design and fabricate a 6-DOF Stewart platform capable of controlled motion in roll, pitch, yaw, surge, sway, and heave, using inverse kinematics computed in real time on an Arduino Uno.

## Design

- **Actuation:** 6× MG90S micro servo motors, mounted on a hexagonal base frame
- **Controller:** Arduino Uno, driving servos via PWM on pins D3, D5, D6, D9, D10, D11
- **Target range of motion:** ±12° roll/pitch, ±8° yaw, ±10 mm heave
- Servo arm and rod geometry calculated to balance range of motion against a compact, lightweight structure
- CAD models/sketches used to validate joint placement and link lengths before fabrication

## Fabrication Outcome

A functional prototype was successfully built and achieved controlled **roll, pitch, and heave** motion within the targeted range, with acceptable positional accuracy for a hobby-grade build. The Arduino executed inverse kinematics in real time to drive all six servos simultaneously.

## Challenges & Fixes

| Challenge | Fix |
|---|---|
| Powering all 6 servos off the Arduino's onboard 5V regulator caused voltage drops and erratic behavior | Switched to a dedicated external 5V/3A supply with shared ground |
| Loose ball-joint connections between push rods and platform introduced play | Identified need for tighter tolerances / locking connectors |
| Each MG90S had a slightly different neutral pulse width | Individually calibrated a `SERVO_NEUTRAL[]` array per servo for a level home position |
| IK singularities at extreme pose combinations (large roll + large yaw) produced servo angles beyond physical travel limits | Added software clamping to keep commanded angles within safe range |

## Scope for Improvement

- Replace MG90S servos with digital metal-gear servos for better torque, repeatability, and reduced backlash
- Add closed-loop feedback via an IMU (e.g. MPU-6050) mounted on the platform to correct drift and improve accuracy

## Repo Contents

- `ROBOTICS-DA_Report.pdf` — full design-and-fabrication report (objectives, outcomes, challenges, images)
- `Stewart Platform` — design photos
- `Stewart Platform.STEP` — CAD file of the Stewarrt Platform

## Team

Kabilan V, Rithin R, Anush Kumar A
B.Tech Mechatronics and Automation, VIT Chennai — Guide: Dr. Pradeep N
