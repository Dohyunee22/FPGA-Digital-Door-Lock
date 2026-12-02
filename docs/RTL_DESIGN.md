# RTL Design

## 1. Hardware Description Language

The original implementation uses Verilog HDL
to describe sequential and combinational logic.

## 2. Registers and Counters

Registers preserve internal state across
clock events.

Counters support internal timing,
input tracking and display scanning.

## 3. Input Conditioning

Mechanical keypad signals are processed
before being interpreted by the controller.

The design uses signal normalization,
successive input samples and event generation.

## 4. State Machine

The primary logical states are initialization,
configuration and verification.

Additional conditions are represented through
state flags and timer-driven behavior.

## 5. Display Architecture

The six-digit display uses separate logical
character codes and segment output patterns.

Time multiplexing allows multiple digits
to share the display data interface.

## 6. Design Considerations

- Deterministic state updates.
- Clear input event boundaries.
- Register initialization.
- Timing consistency.
- Invalid input handling.
- Separation of control and presentation.

## Source Availability

The original Verilog implementation is
documented in the academic design report.

Complete source publication requires
a separate authorship and security review.
