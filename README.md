## Overview

This project was developed as part of **UQD10801 – ROBOCON I**.  
It implements a Bluetooth-controlled motor and servo system using the BBC Micro:bit.

The Micro:bit receives simple UART commands (e.g. `up`, `down`, `left`, `right`, `stop`) over Bluetooth and translates them into PWM and digital pin signals to drive DC motors and a servo in real time.

## Features
- Bluetooth UART command handling
- PWM-based motor speed and direction control
- Servo angle control
- Designed for small robotic vehicle platforms

## Development Environment
This project was built using **Microsoft MakeCode (TypeScript)** for Micro:bit.

## Using the Project in MakeCode
1. Open https://makecode.microbit.org/
2. Click **Import** → **Import URL**
3. Paste:https://github.com/alnezar/kart-microbit-motor-control
4. Open the project to view or modify the firmware

## Notes
This repository represents **introductory embedded systems coursework** and focuses on direct hardware control rather than advanced firmware architecture.
