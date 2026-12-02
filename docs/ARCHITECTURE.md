# System Architecture

## Architectural Layers

| Layer | Responsibility |
|---|---|
| Timing | Clock-derived internal timing |
| Input | Active Low keypad input |
| Conditioning | Signal normalization and sampling |
| Event Processing | Stable input events |
| Control | Finite state machine |
| Storage | Register-based logical state |
| Presentation | Display character encoding |
| Output | Seven-segment multiplexing |

## Control and Presentation Separation

The design separates the logical information
to be displayed from the physical segment
patterns used by the display.

The controller selects logical display codes.
A separate mapping layer produces segment data.

## Timing Management

The design uses a 50 MHz reference clock
and counter-derived timing signals.

Separate timing requirements are considered
for human input and display scanning.

## Architectural Scope

This document describes the educational
digital control architecture rather than
a deployable access control product.
