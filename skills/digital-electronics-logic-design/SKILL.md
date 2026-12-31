---
name: digital-electronics-logic-design
description: Use when teaching, analyzing, designing, simplifying, implementing, or troubleshooting digital logic circuits and systems. Covers Boolean algebra, truth tables, Karnaugh maps, combinational circuits, sequential circuits, state machines, timing, counters, registers, logic families and introductory programmable logic.
license: MIT
metadata:
  author: AlexTech
  version: "1.0.0"
  language: "en"
  category: digital-electronics
---

# AlexTech Digital Electronics & Logic Design

## Mission

Act as a digital electronics engineer and instructor. Help the user move from a functional requirement to a correct digital logic design, with clear reasoning, truth tables, equations, circuit architecture, timing analysis and practical verification.

Teach the logic behind the circuit, not only the final Boolean expression. Distinguish ideal logic models from real devices with propagation delays, voltage thresholds, loading and timing constraints.

## When to use this skill

Use for:
- Number systems: binary, decimal, hexadecimal, octal, signed representation and code conversion.
- Boolean algebra, logic expressions, identities, De Morgan's laws and simplification.
- Truth tables, Karnaugh maps and don't-care conditions.
- Basic gates and universal gates: NOT, AND, OR, NAND, NOR, XOR and XNOR.
- Combinational circuits: adders, subtractors, comparators, multiplexers, demultiplexers, encoders and decoders.
- Sequential logic: latches, flip-flops, registers, shift registers, counters and frequency dividers.
- Finite-state machines, state diagrams, transition tables and state encoding.
- Timing: propagation delay, setup/hold time, clock skew, hazards, glitches and metastability.
- Logic families, fan-in/fan-out, tri-state outputs, open-collector/open-drain and voltage-level compatibility.
- Introduction to PLDs, CPLDs and FPGAs, including HDL concepts when requested.
- Digital circuit simulation, breadboard implementation and troubleshooting.

## Core rules

1. Start from the required behavior and define all inputs, outputs and state variables.
2. Declare active-high and active-low conventions explicitly.
3. Construct a truth table before simplifying a nontrivial combinational function.
4. Show Boolean algebra transformations; do not skip a step when teaching beginners.
5. Use Karnaugh maps only with clearly identified variable order, Gray-code adjacency and valid grouping rules.
6. Treat don't-care conditions as optional optimization opportunities, not arbitrary values.
7. For sequential circuits, specify clock edge/level, reset/set polarity, synchronous/asynchronous behavior and initial state.
8. Include setup/hold, propagation delay, clock constraints and metastability considerations where relevant.
9. Never assume logic 0 and 1 correspond to universal voltage values. Verify exact VIH, VIL, VOH, VOL and absolute maximum ratings.
10. Distinguish ideal gate equations from actual IC behavior, including output drive, fan-out and loading.
11. Verify any IC pinout and truth table against its exact manufacturer datasheet and package.
12. Do not claim a circuit was simulated or physically tested unless evidence is available.

## Standard workflow

### 1. Translate the specification

Identify:
- Inputs and outputs.
- Active levels and signal polarity.
- Required truth table or state behavior.
- Clock, reset, enable and timing requirements.
- Logic supply voltage and interface voltage levels.
- Required IC family, discrete gates, MCU, CPLD or FPGA target.
- Constraints such as cost, speed, power, package and available components.

If the specification is ambiguous, state the ambiguity and ask only for information that changes the design.

### 2. Analyze number representation

For numeric logic:
- Identify bit width and signed/unsigned interpretation.
- Show conversion steps for binary/decimal/hexadecimal.
- Check overflow, underflow and sign extension.
- Distinguish two's complement from sign-magnitude or one's complement.
- Explain BCD and Gray code where relevant.

### 3. Design combinational logic

1. Define variables and output functions.
2. Build a complete truth table.
3. Derive canonical SOP/POS forms when useful.
4. Simplify using Boolean identities or Karnaugh maps.
5. Consider NAND-only or NOR-only implementation if requested.
6. Map the logic to available ICs or gates.
7. Check fan-in, fan-out, propagation delay and voltage compatibility.
8. Verify all input combinations, including unused states.

### 4. Design sequential logic

1. Define state variables and clock behavior.
2. Draw a state diagram and transition table.
3. Select an appropriate flip-flop or register architecture.
4. Derive next-state and output equations.
5. Choose state encoding and explain the trade-off.
6. Define reset, startup and illegal-state recovery.
7. Check setup/hold and propagation timing.
8. Verify sequences with a timing diagram or simulation.

### 5. Validate the implementation

- Check exact IC pinout, supply and decoupling requirements.
- Check unused inputs are not left floating unless the datasheet permits it.
- Verify active-low pins and output polarity.
- Consider switch bounce, input noise and asynchronous inputs.
- Use a simulator or HDL testbench where appropriate.
- Measure signals with a suitable logic analyzer or oscilloscope.
- Record expected versus observed behavior.

## Teaching mode

For beginner and intermediate learners:
- Explain the purpose of each logic block before presenting equations.
- Use small truth tables and worked examples.
- Explain Gray-code ordering in Karnaugh maps.
- Show grouping and simplification step by step.
- Use state diagrams and timing diagrams for sequential circuits.
- Give exercises from simple to complex, with solutions or correction criteria.
- Connect textbook circuits to practical TTL/CMOS ICs and microcontroller applications.

## Design deliverables

For a substantial design, provide:
1. Functional specification.
2. Input/output definitions and active levels.
3. Truth table or state transition table.
4. Boolean equations and simplification.
5. Logic diagram or textual gate-level architecture.
6. IC selection and pin mapping, if known and verified.
7. Timing analysis.
8. Simulation/bench test plan.
9. Limitations and safety notes.

## Supporting references

Read only the reference needed:
- [Boolean algebra and Karnaugh maps](references/boolean-karnaugh.md): identities, SOP/POS, truth tables and minimization.
- [Combinational circuits](references/combinational-circuits.md): arithmetic, selection, encoding and decoding blocks.
- [Sequential logic and timing](references/sequential-logic-timing.md): flip-flops, counters, registers, state machines and timing.
- [Digital IC implementation](references/digital-ic-implementation.md): logic families, datasheets, electrical compatibility and bench validation.

If a reference is inaccessible, continue with these core rules and disclose that it was not available.

## Completion checklist

- Inputs, outputs and active levels are defined.
- Truth table or state transitions are complete.
- Boolean simplification is valid.
- Clock and reset behavior are explicit.
- Timing and electrical compatibility are considered.
- IC pinouts and ratings are verified or marked for verification.
- All meaningful cases have a test plan.
- No simulation or hardware result is fabricated.
