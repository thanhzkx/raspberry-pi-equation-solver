
<h1 align="center">Raspberry Pi Equation Solver</h1>

<p align="center">
  Embedded Systems, Numerical Methods and PCB Development
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Raspberry_Pi-3_B+-C51A4A?style=flat-square">
  <img src="https://img.shields.io/badge/C++-Programming-00599C?style=flat-square">
  <img src="https://img.shields.io/badge/WiringPi-GPIO-339933?style=flat-square">
  <img src="https://img.shields.io/badge/Altium_Designer-PCB-A5915F?style=flat-square">
  <img src="https://img.shields.io/badge/HCMUT-Academic_Project-0055A4?style=flat-square">
</p>

## Overview

A Raspberry Pi-based equation solver designed to find real-valued roots of mathematical equations using numerical methods.

The project combines mathematical expression parsing, numerical computation, GPIO programming, keypad input, LCD visualization, and custom PCB design.

## Key Features

- Hybrid Newton-Raphson and Bisection method
- Finite State Machine (FSM) expression parsing
- Infix-to-postfix expression conversion
- Stack-based expression evaluation
- Matrix keypad scanning and debouncing
- Software-based I2C communication
- LCD result and execution time display
- Custom keypad PCB design

## System Architecture

```mermaid
flowchart LR
    A[Matrix Keypad] --> B[Raspberry Pi]
    B --> C[Expression Parser]
    C --> D[Postfix Evaluation]
    D --> E[Hybrid Root Solver]
    E --> F[I2C LCD]
```

## Numerical Methods

| Method | Purpose |
| :--- | :--- |
| Newton-Raphson | Fast iterative root approximation |
| Bisection | Fallback root-finding method |
| Hybrid Method | Combines both numerical approaches |

| Parameter | Value |
| :--- | :--- |
| Maximum iterations | 100 |
| Numerical tolerance | 0.0001 |
| Initial search interval | [-50, 50] |

## Hardware Components

![Components](assets/images/components.jpg)

| Component | Purpose |
| :--- | :--- |
| Raspberry Pi 3 B+ | Processing and GPIO control |
| 4x6 Matrix Keypad | Mathematical expression input |
| I2C LCD | Equation and result display |
| Custom PCB | Keypad hardware integration |

## Hardware Design

<p align="center">
  <img src="assets/images/keypad.jpg" width="500">
</p>

## Project Gallery

| | |
| :---: | :---: |
| ![Project Image 1](assets/images/1.jpg) | ![Project Image 2](assets/images/2.jpg) |
| ![Project Image 3](assets/images/3.jpg) | ![Project Image 4](assets/images/4.jpg) |

<p align="center">
  <img src="assets/images/5.jpg" width="650">
</p>

## Tools

| Technology | Purpose |
| :--- | :--- |
| C++ | Application development |
| WiringPi | GPIO programming |
| Raspberry Pi | Embedded computing |
| Altium Designer | Schematic and PCB design |

## Project Files

- `src/` — Equation solver source code
- `hardware/` — Schematic and PCB design
- `hardware/libraries/` — Custom Altium libraries
- `docs/` — Project presentation
- `assets/images/` — Project illustrations

---

<p align="center">
  Nguyen Minh Thanh
</p>
