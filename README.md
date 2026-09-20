# Automatic Bowling Machine (FPGA)

Final project for **Hardware Design and Lab.** at National Tsing Hua University, Fall 2023.

We designed and built a two-player automatic bowling machine controlled by two FPGAs. The system detects and returns the bowling ball, detects fallen pins and updates scores, automatically resets the pins between turns, displays game information on a VGA monitor, and provides sound effects.

## Features

- Automatic ball detection and return using an ultrasonic sensor and motorized conveyor
- Pin detection and scoring using infrared sensors
- Automatic pin-reset mechanism controlled by a motor
- Two-player game and round management
- Real-time score and game-state display through VGA
- Sound effects for fallen pins

## Implementation

The system uses two FPGAs:

- **FPGA 1:** game control, pin sensing, scoring, automatic pin reset, VGA display, and audio
- **FPGA 2:** ultrasonic ball detection and conveyor control

The control logic was implemented primarily in Verilog using finite-state machines for the conveyor, pin-reset mechanism, player/round control, and score recording.

## Repository Structure

- `Code/` — FPGA/Verilog source code
- `Report/` — original final project report in Chinese

## Project Report

The full project report contains the system architecture, block diagrams, state-machine diagrams, implementation details, testing results, and discussion of hardware issues encountered during development.

[View the full project report](Report/Group27_report.pdf)
