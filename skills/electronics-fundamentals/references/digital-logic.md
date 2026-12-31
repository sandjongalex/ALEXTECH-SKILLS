# Digital Logic Reference

## Logic conventions

Always define whether signals are active-high or active-low. A bar, suffix such as _n, or bubble on a schematic may indicate active-low behavior; confirm the convention used by the design.

## Basic gates

- NOT: Y = NOT A.
- AND: Y = A AND B.
- OR: Y = A OR B.
- NAND: Y = NOT(A AND B).
- NOR: Y = NOT(A OR B).
- XOR: Y = 1 when inputs differ.
- XNOR: Y = 1 when inputs are equal.

For a multi-input or nontrivial network, create a truth table and verify every input combination.

## Combinational circuits

Examples include multiplexers, demultiplexers, encoders, decoders, comparators and arithmetic circuits. Their outputs depend on current inputs, subject to propagation delay.

## Sequential circuits

Latches and flip-flops store state. Analyze:
- Clock edge or level sensitivity.
- Synchronous versus asynchronous reset/set.
- Setup and hold times.
- Clock-to-output delay.
- Metastability risk when asynchronous signals cross clock domains.
- State transitions and illegal/uninitialized states.

## Counters and registers

Check bit width, rollover, direction, enable, reset behavior and clock frequency. For cascaded logic, include propagation delay and timing margin.

## Electrical compatibility

Do not equate logical 0/1 with universal voltages. Obtain VIH, VIL, VOH, VOL, input leakage, output drive and absolute maximum ratings from the exact device datasheet. Consider pull-ups, open-drain outputs, level shifting and power sequencing.
