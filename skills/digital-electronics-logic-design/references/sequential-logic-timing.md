# Sequential Logic and Timing Reference

## Storage elements

- SR latch: stores state; behavior depends on gate implementation and active input polarity. Identify forbidden input combinations for the selected latch.
- D latch: level-sensitive; output may follow D while enable is active.
- D flip-flop: edge-triggered; captures D at the specified clock edge.
- JK flip-flop: supports set, reset, hold and toggle behavior depending on inputs.
- T flip-flop: toggles state when enabled at its active clock edge.

Do not assume the same input polarity or truth table across all IC implementations. Check the exact datasheet.

## Timing parameters

- Setup time: data must be stable before the active clock edge for the required interval.
- Hold time: data must remain stable after the active clock edge for the required interval.
- Clock-to-Q delay: time from clock edge to output response.
- Propagation delay: time from an input transition to the corresponding output transition.
- Clock skew: difference in clock arrival time across sequential elements.

## Counters and registers

Define bit width, count direction, enable, reset, rollover and clock edge. For ripple counters, account for accumulated propagation delay and intermediate glitches. For synchronous counters, analyze next-state logic and clock timing.

## Finite-state machines

- Moore outputs depend on current state.
- Mealy outputs depend on current state and current inputs.
- Define reset state and behavior after illegal/uninitialized states.
- Choose binary, one-hot or another encoding based on device resources and design constraints.
- Check asynchronous inputs and synchronization requirements.

## Metastability

An asynchronous signal sampled by a flip-flop can violate setup/hold constraints. Use an appropriate synchronizer for single-bit crossings; multi-bit data requires a coherent transfer method, not simply independent synchronizers on each bit.
