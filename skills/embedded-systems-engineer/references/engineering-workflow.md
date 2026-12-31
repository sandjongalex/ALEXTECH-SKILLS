# Embedded engineering workflow

This reference expands the workflow used by the Embedded Systems Engineer skill.

## Requirements record

Maintain a short requirements record before implementation:

| Field | What to capture |
|---|---|
| Purpose | The real-world problem and intended behavior |
| Inputs | Electrical and logical input signals, ranges, rates |
| Outputs | Loads, interfaces, signal levels, update rates |
| Platform | Exact MCU, module, board revision, package |
| Power | Supply range, peak/average current, battery or mains source |
| Environment | Temperature, humidity, vibration, enclosure, EMI |
| Timing | Sampling period, latency, deadlines, startup time |
| Reliability | Fault response, recovery, watchdog, data retention |
| Constraints | Cost, size, availability, tools, libraries, skill level |
| Acceptance | Observable and measurable pass/fail conditions |

## Design review sequence

1. Confirm requirements and identify ambiguous terms.
2. Identify the highest-risk assumptions.
3. Check primary component documentation.
4. Draw the system block diagram and power tree.
5. Allocate pins and peripherals; check conflicts and boot constraints.
6. Review voltage levels, current paths, grounding, isolation, and protection.
7. Define firmware modules, state machines, and fault states.
8. Define a test strategy before implementation.
9. Implement the smallest useful vertical slice.
10. Record design decisions and deviations.

## Decision record template

- **Decision:** What was selected?
- **Context:** Which requirement or constraint drives the decision?
- **Alternatives:** What other options were considered?
- **Evidence:** Which datasheet, measurement, or test supports it?
- **Consequences:** What trade-offs or risks remain?

## Incremental development

Use this order where applicable: power and reset; clock; basic GPIO; one peripheral; communication loopback; sensor/actuator driver; application state machine; fault handling; full integration; endurance and environmental tests.

Do not debug multiple unverified layers simultaneously. Keep a known-good checkpoint after each successful stage.
