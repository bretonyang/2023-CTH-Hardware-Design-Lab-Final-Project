# Automatic Bowling Machine (FPGA)

Final project for **Hardware Design and Lab.** at National Tsing Hua University, Fall 2023.

We designed and built a two-player automatic bowling machine controlled by two FPGAs. The system detects and returns the bowling ball, detects fallen pins and updates scores, automatically resets the pins between turns, displays game information on a VGA monitor, and provides sound effects.

## Demo

https://github.com/user-attachments/assets/eeb61e84-d403-4820-9c51-c13aad5c5583

## Hardware Details

<table>
  <tr>
    <td align="center" width="33%">
      <img src="Code/img/hardware/404096432_3202623633376143_4344644967332469688_n.jpg" width="100%">
      <br>
      <b>Bowling Lane</b>
    </td>
    <td align="center" width="33%">
      <img src="Code/img/hardware/404937994_1094799904875952_3484753924668500660_n.jpg" width="100%">
      <br>
      <b>Ball Return</b>
    </td>
    <td align="center" width="33%">
      <img src="Code/img/hardware/404315907_906815023937471_6322012633492418764_n.jpg" width="100%">
      <br>
      <b>Mechanical Assembly</b>
    </td>
  </tr>
</table>

[View all hardware photos](Code/img/hardware/)


## System Architecture

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Code/img/fpga1_block.JPG" width="100%">
      <br>
      <b>FPGA 1: Game Control and Display</b>
    </td>
    <td align="center" width="50%">
      <img src="Code/img/fpga2_block_diagram.JPG" width="100%">
      <br>
      <b>FPGA 2: Ball Detection and Return</b>
    </td>
  </tr>
</table>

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
