# PLC Architecture and Programming

## Scope

Use this reference to structure programmable logic controller (PLC/PAC) applications. Exact implementation depends on the controller family, firmware, engineering environment and project constraints.

## Architecture before code

Document:
- CPU, firmware, local and remote I/O, task model and communication interfaces.
- Process units, equipment modules, devices and reusable function blocks.
- Operating modes, sequence ownership, command arbitration and restart policy.
- Fault classes, alarm ownership, diagnostic data and maintenance access.
- Required scan/update times and the method used to measure them.

Prefer a layered structure: I/O abstraction and validation, equipment/device control, process sequence, supervisory commands, alarms and diagnostics. Avoid allowing HMI tags or network writes to manipulate physical outputs without a controlled command path.

## IEC 61131-3 languages

- **LD (Ladder Diagram):** useful for discrete logic and maintenance familiarity.
- **FBD (Function Block Diagram):** useful for interconnected control and reusable function blocks.
- **ST (Structured Text):** useful for calculations, data handling and complex algorithms.
- **SFC (Sequential Function Chart):** useful for representing steps and transitions where supported.

Language availability, syntax and execution semantics vary by platform. Verify the applicable edition and vendor implementation rather than assuming identical behavior.

## Tasks and scan behavior

Determine task type, priority, period, watchdog, execution order and I/O update behavior from vendor documentation. Distinguish:
- Input image or process-image sampling.
- Program execution.
- Output image transfer or immediate I/O access.
- Asynchronous communications and interrupt/event tasks.

Do not assume every I/O module updates synchronously with every program scan. Measure timing where it matters.

## Sequence design

Represent sequences with explicit states such as Idle, Starting, Running, Stopping, Complete and Faulted. For every transition define:
- Guard conditions and permissives.
- Timeout and fault response.
- Operator abort or reset behavior.
- Restart behavior after power loss or controller reset.
- Outputs that must be de-energized or otherwise controlled.

Avoid implicit sequence state encoded only in scattered bits or timer side effects. Document retentive state and validate it during restart tests.

## Timers, counters and data

Check timer resolution, time base, retentive behavior, overflow and execution semantics. Define counter limits and reset behavior. Use explicit types and units; protect conversions and arithmetic from overflow, truncation and invalid values.

For analog values, separate raw counts, engineering-unit values, quality/status and alarm evaluation. Use named constants for ranges and scaling coefficients, sourced from hardware configuration.

## Software quality

- Use consistent tag naming, comments where they explain intent, and version-controlled project exports where possible.
- Encapsulate repeated device behavior in tested function blocks.
- Keep safety-rated logic in an appropriate safety system and lifecycle.
- Review cross-task data access, race conditions and shared-variable ownership.
- Make diagnostics actionable: identify device, fault, timestamp and recovery guidance.
- Avoid undocumented forcing and temporary commissioning logic in production.
- Use code review, static analysis and test cases where supported.

## Verification

Test normal sequence, all transition guards, timeout, invalid input, communication loss, restart, mode changes and simultaneous commands. Use simulator or test rig where available; confirm actual field behavior during controlled commissioning. Record controller model, firmware, software version and test evidence.

## Vendor-specific facts

For instruction names, addressing, task limits, memory behavior, timers, retentive tags, safety features and online-change behavior, use the exact vendor manual for the target model and firmware. Never invent menu paths or memory addresses.
