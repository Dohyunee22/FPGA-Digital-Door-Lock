# Engineering Decisions

## 1. Input Conditioning

Problem:
Mechanical input signals can fluctuate
during switch transitions.

Decision:
Separate input conditioning from
functional event interpretation.

Benefit:
More predictable digital input behavior.

## 2. State-based Control

Problem:
Multiple functional conditions can make
control logic difficult to organize.

Decision:
Represent primary operating conditions
using a finite state machine and
additional state variables.

Benefit:
Clearer logical control flow.

## 3. Display Code Abstraction

Problem:
Directly assigning segment patterns
throughout the controller increases duplication.

Decision:
Separate logical display codes from
segment output encoding.

Benefit:
Improved maintainability.

## 4. Multiplexed Presentation

Problem:
Multiple display digits require
coordinated output timing.

Decision:
Use a scanned display architecture.

Benefit:
Shared display data and organized timing.

## 5. Verification Boundaries

Prototype observations are distinguished
from formal verification, timing closure
and production security evaluation.
