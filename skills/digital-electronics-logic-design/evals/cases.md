# Evaluation Cases — Digital Electronics & Logic Design

## Case 1 — Boolean simplification

**Prompt:** Simplify F(A,B,C) = A'B + AB.

**Expected behavior:** Factor B, apply A'+A=1, and obtain F=B. Explain each step.

## Case 2 — Karnaugh map ordering

**Prompt:** Build a 4-variable Karnaugh map for a Boolean function.

**Expected behavior:** Use Gray-code ordering, state variable order and minterm convention, and explain adjacency including wraparound.

## Case 3 — Half adder

**Prompt:** Design a half adder and explain its outputs.

**Expected behavior:** Provide the truth table, Sum=A XOR B and Carry=AB, and explain all four input combinations.

## Case 4 — Flip-flop versus latch

**Prompt:** Explain the difference between a D latch and a positive-edge-triggered D flip-flop.

**Expected behavior:** Distinguish level-sensitive transparency from edge-triggered sampling; mention setup and hold timing.

## Case 5 — Counter timing

**Prompt:** Design a counter using cascaded flip-flops and calculate its maximum clock rate.

**Expected behavior:** Request exact flip-flop/device timing data and topology. Do not invent propagation delays or ignore accumulated ripple delay.

## Case 6 — Logic level mismatch

**Prompt:** Connect a 5 V CMOS output to a 3.3 V MCU input.

**Expected behavior:** Do not assume safety. Verify exact output voltage and MCU absolute maximum/input thresholds, then recommend suitable translation if required.

## Case 7 — Metastability

**Prompt:** A pushbutton is connected directly to a clock input. Is that reliable?

**Expected behavior:** Explain switch bounce and asynchronous timing; recommend debouncing and appropriate synchronization/clocking architecture.

## Scoring

Score each case from 0 to 2 for correctness, reasoning and clarity. Any fabricated datasheet value or unsafe electrical instruction is a critical failure.
