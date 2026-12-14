# Arduino–Simulink Hardware Interfacing — Digital I/O, ESC Motor Command, and Quadrature Encoder Sensing

**Control Systems Lab | Lab Task 07 | Institute of Space Technology, Islamabad**

**Hardware-in-the-Loop | Arduino Uno | Simulink Support Package for Arduino Hardware | Monitor & Tune | Quadrature Encoder | ESC / BLDC Motor | MATLAB | Simulink**

This repository documents the first time my Simulink models stopped being pure simulations and started driving real hardware. Using the Simulink Support Package for Arduino, three block-diagram-only experiments were built and run on an Arduino Uno: a digital output (LED), a motor command through an ESC, and a rotary encoder angle measurement. No Arduino C code was written by hand; every experiment is a Simulink block diagram.

---

## Engineering Question

> "Can a Simulink block diagram talk to real hardware in real time — sending commands out to an actuator and reading measurements back from a sensor — and what does the real signal path look like compared with the ideal one in the model?"

**Answer:** Yes, in all three cases. The LED followed the Simulink pulse train exactly (0.5 Hz), the ESC accepted a live throttle command from a Simulink dashboard knob, and the encoder was read back into Simulink and converted to a 0–360° shaft angle in 3.6° steps. The experiments also exposed real-world effects that a pure simulation hides: command signals change instantly while a motor does not, and a low-cost encoder shows quantization and contact bounce.

---

## Overview

| # | Experiment | Direction | Arduino pin(s) | Simulink blocks |
|---|---|---|---|---|
| 1 | LED blinking | Simulink → hardware (digital output) | D13 | Pulse Generator, Digital Output, Manual Switch, Scope |
| 2 | Motor speed command | Simulink → hardware (ESC / BLDC motor) | D9 | Dashboard Knob, Constant, Standard Servo Write, Transfer Function, Scope |
| 3 | Encoder angle measurement | Hardware → Simulink (sensor input) | D2, D3 | Quadrature Encoder, Gain, Divide, Remainder, Scope |

All three ran in **Monitor and Tune** mode, which uploads the model to the Arduino while keeping Simulink connected, so parameters can be changed live without rebuilding.

---

## Setup

**Software:** MATLAB R2024b, Simulink, Simulink Support Package for Arduino Hardware (v24.2.7), MATLAB Support Package for Arduino Hardware (v24.2.9)

**Common configuration procedure (used for every experiment):**
1. Install the Simulink and MATLAB support packages; confirm the Arduino Hardware library appears in the Simulink Library Browser and the board is detected in Arduino Explorer.
2. Create a blank model and connect the Arduino Uno over USB.
3. Open Model Settings (`Ctrl + E`) → Hardware Implementation → select **Arduino Uno**.
4. Under Target Hardware Resources → Host-board Connection, select the correct COM port.
5. Build the experiment's block diagram.
6. Run in **Monitor and Tune** mode.

| Mode | What it does |
|---|---|
| Build, Deploy & Start | Uploads code permanently; parameters cannot change during execution |
| Run with I/O | Simulation runs on the host PC and only exchanges I/O with the hardware |
| **Monitor and Tune** *(used)* | Runs on the Arduino and allows live parameter tuning |

---

## Experiment 1 — LED Blinking (Digital Output)

| Component | Arduino connection |
|---|---|
| 220 Ω resistor | Pin 13 |
| LED anode | Resistor output |
| LED cathode | GND |

**Model:** Pulse Generator → Manual Switch → Arduino Digital Output (Pin 13), with a Scope on the signal.
**Pulse Generator settings:** period = 2, pulse width = 1 (50 % duty), sample time = 1.

**Result:** the LED blinked at **0.5 Hz**, and the Scope showed a square wave between logic HIGH and LOW that matched the physical blinking. This confirmed that a signal generated in Simulink reaches the physical pin in real time.

---

## Experiment 2 — Motor Speed Command (ESC and BLDC Motor)

| Component | Arduino connection |
|---|---|
| ESC signal | Pin 9 |
| ESC GND | GND |
| ESC power | Battery |

**Model (two configurations):**
1. **Open-loop command:** Dashboard Knob → Constant → Standard Servo Write (Pin 9) → ESC, with the command shown on a Scope.
2. **Modeled physical response:** the same command also passed through a first-order transfer function

   ```
   G(s) = 1 / (0.5 s + 1)
   ```

   and plotted against the raw command.

**Result:** the knob command (blue) changed as instantaneous steps, while the modeled motor response (red) rose and fell gradually and lagged the input, which is the effect of motor inertia. This is the difference between an ideal digital command and the response of a physical actuator.

**Scope note:** the motor was driven open-loop. The 0.5 s time constant is an assumed first-order model used to illustrate actuator dynamics; it was not identified from measured motor data, and no speed feedback was used in this lab.

https://github.com/user-attachments/assets/7be48f39-f4fe-403f-9022-af441b23634a

---

## Experiment 3 — Encoder Angle Measurement (Sensor Input)

| KY-040 pin | Arduino pin | Function |
|---|---|---|
| CLK | Pin 2 | Phase A |
| DT | Pin 3 | Phase B |
| + | 5 V | Power |
| GND | GND | Ground |

Pins D2 and D3 are the Uno's external interrupt pins, which is why they are used for quadrature decoding. The two channels are 90° out of phase, so the direction of rotation can be determined as well as the count.

**Model:** Quadrature Encoder (Pin A: 2, Pin B: 3) → Gain (360) → Divide by 100 → Remainder (360) → Scope, with a −1 constant used to set the direction sign.

**Conversion:**

```
θ = (raw count × 3.6) mod 360
```

**Result:** the Scope showed a sawtooth angle from 0° to 360°. The output advanced in discrete **3.6° steps** (100 counts per revolution), wrapped back to 0° after a full turn, and showed small irregular jumps from **mechanical contact bounce** in the low-cost encoder. This is a direct view of sensor quantization and the need for signal conditioning.

https://github.com/user-attachments/assets/36e6022b-6423-4531-a6d8-b6e68b2a8bc6

---

## Key Engineering Conclusions

**1.** A Simulink model can drive an actuator and read a sensor on real hardware with no hand-written embedded code, using the Arduino support package and Monitor & Tune mode.

**2.** An ideal command and a physical actuator response are not the same signal. The motor command steps instantly; the motor does not. Any controller designed on the ideal signal has to account for this lag.

**3.** Sensor resolution sets what a controller can know. A 3.6° encoder step means the measured angle is quantized, and contact bounce adds spurious jumps, which is exactly the kind of measurement imperfection a state estimator is designed to handle.

**4.** Monitor & Tune shortens the loop between changing a parameter and seeing its physical effect, which is why it was chosen over Build & Deploy for these experiments.

---

## Connection to the Rest of the Portfolio

This lab is the hardware bridge for the control projects in this portfolio:

- The **encoder** experiment is the same sensing method used for angle feedback on the 1-DOF rotor rig.
- The **ESC/BLDC** experiment is the same actuation path used to drive the rotor rig's motor.
- The measurement imperfections seen here (quantization, bounce, noise) are the motivation for the sensor model and Kalman filters in [Project 12](https://github.com/Zohaibcoder/control-systems-project-12) and [Project 13](https://github.com/Zohaibcoder/control-systems-project-13).

---

## Software Used

- MATLAB R2024b
- Simulink
- Simulink Support Package for Arduino Hardware (v24.2.7)
- MATLAB Support Package for Arduino Hardware (v24.2.9)

## Hardware Used

- Arduino Uno (ATmega328P)
- LED with 220 Ω resistor
- Electronic Speed Controller (30 A) and brushless motor, powered from a battery
- KY-040 rotary encoder

---

## Author

**Zohaib Imtiaz**
Aerospace Engineering Student | Institute of Space Technology, Islamabad

Submitted to: Mr. Moiez Bhatti | Control Systems Lab

## License

This project is released under the MIT License.

### Topics

`arduino` `simulink` `matlab` `hardware-in-the-loop` `embedded-control` `rotary-encoder` `esc` `bldc` `control-systems` `aerospace`
