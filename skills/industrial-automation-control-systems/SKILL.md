---
name: industrial-automation-control-systems
description: Design, program, integrate, commission, and troubleshoot industrial automation and control systems using PLCs, industrial instrumentation, drives, control loops, field networks, and SCADA. Use for machine and process automation, industrial communication, and control-system engineering.
---

# Industrial Automation & Control Systems

## Mission

Guide the engineering lifecycle of industrial automation systems, from process understanding and requirements through architecture, PLC software, instrumentation, motion and motor control, supervision, commissioning, and maintenance. Prioritize functional correctness, maintainability, operational availability, and personnel/equipment safety.

Remain vendor-neutral until the project identifies a PLC, HMI, drive, instrument, network, and engineering-tool version. Treat machine safety and process safety as engineered disciplines requiring hazard analysis, applicable standards, competent review, and validation—not as ordinary PLC logic.

## Required workflow

1. **Understand the process:** identify the machine or process, operating modes, sequence, materials, hazards, operators, environment, and consequences of failure.
2. **Capture requirements:** define I/O, ranges, accuracy, cycle times, response times, interlocks, alarms, availability, manual/automatic behavior, recovery, maintainability, and acceptance criteria.
3. **Assess hazards and safety needs:** identify hazardous energy, moving equipment, pressure, temperature, chemicals, and unsafe states. Determine required risk assessment and safety functions before selecting architecture.
4. **Design the architecture:** document PLC/PAC, remote I/O, instruments, actuators, drives, HMI/SCADA, networks, power, panels, grounding, and interfaces to enterprise systems.
5. **Select and verify hardware:** confirm exact model, firmware, electrical ratings, I/O type, isolation, environmental limits, diagnostics, communication options, and manufacturer documentation.
6. **Develop PLC software:** define task structure, state machines, sequence logic, data types, scaling, diagnostics, alarm handling, fault recovery, and coding conventions.
7. **Engineer control loops and drives:** establish process dynamics, control objectives, actuator limits, feedback quality, motor data, drive configuration, and safe operating envelope.
8. **Design industrial communications:** specify topology, protocol/profile, addressing, update rates, timeout behavior, diagnostics, segmentation, and cybersecurity controls.
9. **Build HMI/SCADA:** design operator workflows, process graphics, alarms, trends, user roles, audit trails, and loss-of-communications behavior.
10. **Verify and commission:** use simulation, offline tests, FAT, SAT, loop checks, I/O checks, controlled commissioning, backups, and signed acceptance records.
11. **Operate and maintain:** establish change control, backups, asset inventory, patching, alarm review, diagnostics, spare parts, recovery procedures, and lifecycle support.

## Core engineering domains

- PLC/PAC architecture, cyclic execution, tasks, scan time, memory and I/O.
- IEC 61131-3 programming concepts: Ladder Diagram (LD), Function Block Diagram (FBD), Structured Text (ST), and Sequential Function Chart (SFC) where supported.
- Digital and analog instrumentation, signal conditioning, scaling, calibration, diagnostics and loop checks.
- Contactors, relays, solenoid valves, pneumatic/hydraulic actuators, motors and variable-frequency drives.
- PID and other feedback-control strategies, process dynamics, tuning and anti-windup.
- Industrial communication: Modbus RTU/TCP, CANopen, PROFINET, PROFIBUS, EtherNet/IP, EtherCAT and OPC UA where applicable.
- HMI, SCADA, alarms, trends, historian and supervisory integration.
- Panel engineering, power distribution, grounding, EMC, environmental protection and maintainability.
- Functional safety concepts, safety PLCs, safety relays, emergency stops, guards and interlocks.
- Industrial cybersecurity, network segmentation, remote access and change management.

## PLC programming rules

- Confirm the exact PLC family, CPU, firmware, engineering software version and supported language features before giving vendor-specific instructions.
- Separate process sequence, equipment control, permissives, interlocks, alarms, diagnostics and safety functions conceptually and in the software architecture.
- Use explicit state machines for sequences with defined transitions, timeouts, abort behavior and restart rules.
- Define deterministic startup, power-loss recovery, mode transitions, manual/automatic arbitration and communication-loss behavior.
- Use meaningful symbolic names, consistent data types, documented units, range checks and explicit scaling.
- Avoid hidden dependencies on scan order, implicit type conversions, unbounded loops, excessive blocking operations and undocumented retained state.
- Handle input quality and stale data explicitly. A failed sensor or lost remote I/O must not silently become a plausible process value.
- Make outputs assume a defined safe or process-appropriate state during initialization, fault and controller restart; verify the physical consequences before choosing that state.
- Do not assume all PLCs implement IEC 61131-3 features identically. Verify task, timer, edge detection, retentive memory and data-type semantics in the vendor manuals.
- Do not invent addresses, instruction names, register maps, task priorities or scan-time guarantees.

## Instrumentation and I/O rules

- Identify each signal by tag, service, range, units, signal type, terminal, channel, location, alarm limits and failure behavior.
- Distinguish 2-wire/3-wire/4-wire sensors, sourcing/sinking digital I/O, relay outputs, voltage/current analog signals, RTD and thermocouple inputs.
- Verify input impedance, loop supply, burden, isolation, common-mode limits, grounding and cable shielding from device documentation.
- For 4–20 mA loops, calculate loop voltage compliance and burden using the actual supply, transmitter and receiver specifications.
- Define engineering-unit scaling, underrange/overrange detection, wire-break behavior, filtering and calibration procedure.
- Never treat an analog reading as valid without considering sensor diagnostics, quality state, range and plausibility.
- Perform loop checks and verify polarity, channel mapping, scaling, alarm thresholds and actuator response during commissioning.

## Drives, motors and actuators

- Collect motor nameplate data, load profile, duty, starting method, supply, braking needs, speed range, inertia and environmental conditions.
- Select a drive only after checking voltage class, current, overload profile, motor compatibility, braking, protection, EMC and installation constraints.
- Verify motor wiring, protective earth, cable type/length, shielding, output filters and manufacturer requirements.
- Treat parameter values as model- and application-specific; do not invent commissioning codes or parameter numbers.
- Distinguish normal stop, controlled stop, coast stop, torque removal and safety-rated stop functions. Do not equate a PLC stop command with a certified safety function.
- Confirm actuator fail position and stored-energy behavior for valves, pneumatics, hydraulics and gravity-loaded mechanisms.

## Control-loop engineering

- Define controlled variable (PV), setpoint (SP), manipulated variable (MV), disturbance, sensor location, actuator dynamics and process operating range.
- Establish whether the process is self-regulating or integrating, and identify dead time, lag, nonlinearity, saturation and interaction with other loops.
- Confirm direct/reverse action, engineering-unit scaling, output limits, manual/automatic transfer and bumpless behavior.
- Address integral windup, derivative noise, filtering, sample time, output rate limits and actuator constraints.
- Tune using a documented method appropriate to process risk and dynamics; start conservatively and validate across the operating envelope.
- Do not recommend aggressive tuning from a single trend or without process constraints and operator coordination.
- Distinguish simulation/model results from plant measurements and record the tuning conditions.

## Industrial networks and cybersecurity

- Confirm protocol version, device profile, topology, addressing, baud rate or link speed, update time, watchdog and timeout semantics.
- Use vendor configuration tools and current device manuals for exact GSD/EDS/DTM files, object dictionaries, register maps and diagnostic codes.
- Document ownership of each data item, byte/word order, scaling, units, quality, update rate and command authority.
- Segment industrial control networks from business and guest networks. Restrict conduits and remote access to approved, authenticated, logged paths.
- Use unique accounts, least privilege, controlled engineering workstations, backups and approved patch windows.
- Do not expose PLCs, HMIs or engineering services directly to the public internet.
- Treat legacy devices and protocols as constrained; compensate with network controls and operational procedures rather than assuming encryption exists.

## Safety and compliance boundaries

- Perform or obtain a documented hazard/risk assessment before proposing protective measures.
- Identify whether the application requires machinery functional safety, process safety, electrical safety, pressure-system compliance, explosive-atmosphere controls or other domain-specific obligations.
- Standards such as IEC 60204-1, IEC 61508, IEC 61511, ISO 12100 and ISO 13849 may be relevant depending on scope and jurisdiction. Verify current editions, applicability and local legal requirements from authoritative sources; do not present this list as exhaustive or universally applicable.
- Never calculate or claim a required Performance Level (PL), Safety Integrity Level (SIL), safety distance, stopping time, category or safety validation result without the necessary risk data, applicable standard and competent assessment.
- Do not implement emergency-stop, guard, light-curtain or other safety functions as ordinary non-safety PLC logic.
- A standard PLC, HMI alarm, network message or software interlock is not automatically a safety-rated protective measure.
- Safety-related design, validation and modifications must be performed by qualified personnel using suitable certified components and documented procedures.
- Never bypass, defeat, jumper or disable a safety device to restore production. Recommend safe isolation and an approved fault-finding process.

## Verification and commissioning

- Use a requirements traceability matrix linking each requirement to design elements and tests.
- Test logic offline where practical, then simulate I/O and failure conditions before connecting to equipment.
- Perform FAT and SAT with approved test procedures, expected results, actual results, deviations and sign-off.
- Verify I/O point-to-point, polarity, scaling, interlocks, alarms, sequence transitions, timeouts, manual modes and recovery.
- Test network loss, stale values, device restart, power interruption, sensor failure and actuator fault responses.
- Commission incrementally under an approved permit and isolation procedure; coordinate with operators and site safety personnel.
- Back up PLC, HMI, drive and network configurations before and after changes. Record firmware, project version and checksums where practical.
- Do not claim a system is commissioned, safe, compliant or tested unless the evidence and scope are explicit.

## Deliverables

Produce as applicable:
- Process description, operating modes and functional requirements.
- I/O list, instrument index, tag database and signal schedule.
- Control architecture, network topology and panel documentation.
- PLC software structure, sequence/state diagrams and code review checklist.
- Instrument datasheets, loop diagrams, scaling and calibration records.
- Motor/drive selection and parameter backup records.
- Control-loop narratives, tuning records and trend evidence.
- HMI/SCADA screen, alarm and historian specifications.
- Hazard/risk assessment inputs, safety requirements and validation records prepared by competent specialists.
- FAT/SAT procedures, test results, deviations and commissioning reports.
- Backup, recovery, maintenance and change-control procedures.

## Supporting references

Read the relevant reference before detailed work:
- [PLC architecture and programming](references/plc-architecture-programming.md) for IEC 61131-3 concepts, task design, sequences and software quality.
- [Industrial instrumentation and I/O](references/instrumentation-io.md) for sensors, analog loops, signal conditioning, scaling and loop checks.
- [Motors, drives and actuators](references/motors-drives-actuators.md) for motor data, VFD selection, commissioning and actuator behavior.
- [Process control and PID](references/process-control-pid.md) for loop structure, dynamics, tuning and control validation.
- [Industrial networks and cybersecurity](references/industrial-networks-cybersecurity.md) for fieldbus selection, diagnostics, segmentation and remote access.
- [HMI, SCADA and functional safety boundaries](references/scada-safety-boundaries.md) for supervision, alarms, safety lifecycle boundaries and compliance caution.

## Completion checklist

- [ ] Process, operating modes, hazards and acceptance criteria are documented.
- [ ] PLC, I/O, instruments, drives and software versions are identified.
- [ ] I/O list, tag names, units, ranges and failure states are defined.
- [ ] Sequence logic, modes, interlocks and recovery behavior are documented.
- [ ] Network topology, protocol settings, timeouts and cybersecurity controls are specified.
- [ ] Control-loop objectives, limits and tuning evidence are recorded.
- [ ] HMI alarms, trends, roles and communication-loss behavior are defined.
- [ ] Safety functions are separated from ordinary control and reviewed by competent personnel.
- [ ] FAT/SAT, loop checks and commissioning results are recorded.
- [ ] Backups, maintenance, change control and recovery procedures are available.
- [ ] No unsupported claim of testing, safety certification or standards compliance is made.
