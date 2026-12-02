# FPGA Digital Door Lock

**Digital Logic Design & RTL Engineering**

![Verilog](https://img.shields.io/badge/HDL-Verilog-234BBE)
![FPGA](https://img.shields.io/badge/Hardware-FPGA-191919)
![FSM](https://img.shields.io/badge/Architecture-FSM-23784B)
![Status](https://img.shields.io/badge/Status-Academic_Prototype-D4A017)

## 01. Project Overview

An academic FPGA-based digital access control
prototype developed in December 2025.

The project explores digital system design using
Verilog HDL, finite state machines, keypad input
processing, register-based control and multiplexed
seven-segment displays.

## 02. Project Information

| Category | Description |
|---|---|
| Project | FPGA Digital Door Lock |
| Period | December 2025 |
| Domain | Digital Logic Design |
| Language | Verilog HDL |
| Platform | FPGA Kit |
| Reference Clock | 50 MHz |
| Input | 16-key keypad |
| Display | Six-digit seven-segment |
| Architecture | FSM and sequential logic |
| Team | Two-person academic project |
| Status | Academic prototype |

## 03. Engineering Objectives

- Design synchronous digital control logic.
- Convert physical input signals into logical events.
- Handle invalid and ambiguous input conditions.
- Organize system behavior using state transitions.
- Coordinate timing, registers and display outputs.
- Validate prototype behavior through hardware observation.

## 04. System Architecture

```mermaid
flowchart TD
    A[Reference Clock] --> B[Timing Generation]
    C[Keypad Input] --> D[Input Conditioning]
    B --> D
    D --> E[Key Event Processing]
    E --> F[Finite State Machine]
    F --> G[Control Registers]
    F --> H[Display Encoding]
    B --> I[Display Multiplexing]
    H --> I
    I --> J[Seven-segment Display]
```

## 05. Core Engineering Features

### Input Processing

- Active Low input interpretation.
- Input signal normalization.
- Two-stage input sampling.
- Debouncing.
- Event-based input processing.
- Input boundary management.

### Digital Control

- Finite state machine architecture.
- Register-based state representation.
- Counter and timer management.
- State-dependent input processing.
- Authentication-state representation.
- Exception and reset handling.

### Display Engineering

- Six-digit display architecture.
- Numeric and character encoding.
- Lookup-table-based segment mapping.
- Time-multiplexed output.
- Logical status messages.

## 06. Development Outcomes

The original 98-page design report documents
the project requirements, implementation structure,
Verilog code explanations, block diagrams,
hardware observation photographs and references.

The report records prototype observations
for normal input, state transitions, display
behavior and selected exceptional conditions.

## 07. Technical Documentation

- [System Architecture](docs/ARCHITECTURE.md)
- [RTL Design](docs/RTL_DESIGN.md)
- [Engineering Decisions](docs/ENGINEERING_DECISIONS.md)
- [Validation](validation/VALIDATION.md)
- [Technical Limitations](docs/LIMITATIONS.md)
- [Project Contributions](CONTRIBUTIONS.md)

## 08. Publication Scope

This repository provides a public-facing technical
summary of an academic prototype.

The original report, personal information,
authentication constants and sensitive access
control implementation details are not included
in this publication.

## 09. Engineering Limitations

The project is an educational digital logic
prototype, not a production security product.

No commercial security certification, independent
penetration testing or measured reliability
claims are made.

## 10. Related Project

[Accessible Dial](https://github.com/Dohyunee22/Accessible-Dial)

An embedded software and interactive WebAssembly
simulation project developed in December 2026.

---

Academic Engineering Portfolio / 2025
