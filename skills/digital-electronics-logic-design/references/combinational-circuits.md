# Combinational Circuits Reference

Combinational outputs depend on current inputs (subject to propagation delay), not stored state.

## Arithmetic blocks

- Half adder: Sum = A XOR B; Carry = AB.
- Full adder: Sum = A XOR B XOR Cin; Cout = AB + ACin + BCin.
- Subtractors: define borrow convention before deriving equations.
- Ripple-carry adders: simple but carry delay grows with bit width.
- Comparators: distinguish equality, greater-than and less-than outputs.

## Selection and routing

- Multiplexer: selects one of multiple data inputs using select lines.
- Demultiplexer: routes one input to one selected output.
- Decoder: converts a code into one-of-many outputs; check enable and active output polarity.
- Encoder: maps an active input to a code; priority encoders define behavior when multiple inputs are active.

## Design checklist

- Define all input combinations, including invalid or unused codes.
- Specify output polarity and enable behavior.
- Verify truth table and simplified equations.
- Consider propagation delay and fan-out.
- Check IC supply voltage, pinout, unused input handling and output drive.
