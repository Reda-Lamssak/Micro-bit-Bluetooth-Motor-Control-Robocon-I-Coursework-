# Bluetooth Motor & Servo Control with BBC Micro:bit

This repository contains firmware and documentation for a Bluetooth‑controlled robotic vehicle using the BBC **Micro:bit** as the main controller.  
The system receives motion and servo commands over Bluetooth UART and converts them into PWM and digital outputs to drive DC motors and a hobby servo in real time.

## Project Overview

- Developed as part of the **UQD10801 – ROBOCON I** coursework for a microcontroller and robotics module.  
- Demonstrates how a Micro:bit can act as a wireless motor controller for a small vehicle platform.  
- Suitable as a reference for beginners who want to integrate Bluetooth control, DC motors, and servos on the Micro:bit.

## Role and Responsibilities

This project was completed in a team setting.  
Your contributions focused on **hardware integration and wiring**:

- Assembled the vehicle chassis, mounting the BBC Micro:bit, motor driver module, DC motors, servo, and battery pack.  
- Designed and implemented all **wiring** between the Micro:bit, motor driver, power rails, motors, and servo according to the circuit requirements.  
- Verified correct pin mapping for PWM and direction signals and resolved issues such as loose connections, polarity mistakes, and power‑supply instability.  
- Supported bench testing to confirm that Bluetooth commands (e.g. `up`, `down`, `left`, `right`, `stop`) produced the expected motor and steering responses.

## System Overview

- The Micro:bit receives **UART text commands over Bluetooth** from a paired device (phone or PC).  
- Each command is parsed and mapped to a motion mode (forward, reverse, turn left/right, stop) or a servo position.  
- Motion commands control two DC motors through a motor driver using digital direction pins plus PWM speed signals.  
- Servo commands set the steering/angle of a standard hobby servo via a PWM output.

## Features

- Bluetooth UART command handling using the Micro:bit radio/BLE stack.  
- PWM‑based speed and direction control for a pair of DC motors.  
- Servo angle control for steering or mechanism actuation.  
- Simple, command‑driven protocol that can be sent from a phone app, terminal, or custom controller.  
- Real‑time response suitable for small robotic platforms and coursework demonstrations.

## Hardware Setup

Typical hardware used in this project:

- BBC **Micro:bit** (v1 or v2).  
- Motor driver module (e.g. dual H‑bridge) for two DC motors.  
- Two DC motors with wheels and a small chassis / kart platform.  
- One standard hobby servo (for steering or other motion).  
- Battery pack appropriate for the motor driver and motors.  
- Jumper wires and USB cable for programming.
**Wiring highlights (your part):**

- Connect Micro:bit PWM pins (e.g. P0, P1, P2 – or as defined in code) to the motor driver speed inputs and servo signal.  
- Connect digital pins to motor driver direction inputs (IN1/IN2, IN3/IN4).  
- Share a common ground between Micro:bit, motor driver, and battery negative terminal.  
- Provide motor supply voltage to the motor driver (separate from the 3.3 V logic side of the Micro:bit).
  

### Hardware Example
![Micro:bit motor driver wiring](https://github.com/user-attachments/assets/16c30c54-2db6-40ff-b27c-0d14036c3ec8)

*BBC Micro:bit starter kit used for the project.*


![Prototype robotic vehicle](https://github.com/user-attachments/assets/0dcaf867-17d9-42e9-920c-fc77db159ded)
* vehicle*

---

## Development Environment

- **Platform:** Microsoft MakeCode (JavaScript/TypeScript view or Blocks).  
- **Target device:** BBC Micro:bit.  
- **Programming model:** Event‑driven, reading UART/Bluetooth messages and updating PWM/digital outputs in response.
  
---

## Getting Started

1. **Open the project in MakeCode**  
   - Go to: https://makecode.microbit.org  
   - Click **Home → Import → Import URL**.  
   - Paste this repository’s URL and select **Import** to load the project.

2. **Review and configure pin assignments**  
   - Open the main program file and check which pins are used for:  
     - Left and right motor speed (PWM)  
     - Left and right motor direction  
     - Servo output  
   - Make sure these match your actual wiring on the motor driver and servo.

3. **Pair the Micro:bit over Bluetooth**  
   - Flash the compiled program to the Micro:bit via USB.  
   - Use the Micro:bit mobile app or a Bluetooth UART terminal to pair with the board.  
   - Note the expected command strings (for example: `up`, `down`, `left`, `right`, `stop`, `servo90`, etc.).

4. **Send control commands**  
   - From the phone or terminal, send one of the predefined commands.  
   - Verify that the motors and servo respond correctly (move forward, reverse, turn, stop, or change angle).  
   - If motion is reversed or incorrect, swap motor leads or adjust direction logic in the code.

5. **Tune motion behaviour**  
   - Adjust PWM values in the code to change speed.  
   - Modify timing or ramping if you want smoother starts/stops.  
   - Update the command parser to support additional behaviours (e.g. different speed levels or servo angles).

## Repository Contents

- Micro:bit MakeCode source for Bluetooth UART parsing and motor/servo control.  
- Configuration comments describing the pin mapping for motors, servo, and UART.  
- Basic documentation on hardware connections and usage so other students can reproduce the setup.

## Possible Extensions

- Add obstacle detection using ultrasonic or IR distance sensors.  
- Implement multiple speed levels (e.g. `up1`, `up2`, `up3` for slow/medium/fast).  
- Send telemetry back over Bluetooth (battery level, last command, error codes).  
- Integrate with a custom mobile UI instead of a generic UART terminal.

## Key Learnings
- Parsing and handling Bluetooth UART commands on a constrained device
- Implementing PWM for motor speed and servo angle control
- Understanding timing and responsiveness limitations of Micro:bit hardware
- Basic integration of software commands to physical actions

---

