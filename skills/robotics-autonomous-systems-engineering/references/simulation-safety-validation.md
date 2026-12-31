# Simulation, Safety and Validation

## Simulation purpose and limits

Use simulation to explore geometry, kinematics, dynamics, sensor models, planning and failure cases before hardware testing. Record simulator, model, physics settings, sensor assumptions, timestep and software versions.

A simulation is only as useful as its model and assumptions. Differences in friction, backlash, latency, noise, lighting, contact dynamics and actuator limits can invalidate results. Do not present simulated success as proof of real-world safety or performance.

## Test pyramid

1. Unit tests for algorithms, math, state machines and message conversions.
2. Component tests for motors, encoders, sensors, power and communications.
3. Software integration tests for nodes, transforms, QoS and command arbitration.
4. Simulation and scenario tests for nominal and edge conditions.
5. Hardware-in-the-loop tests where appropriate.
6. Controlled physical tests with measured acceptance criteria.
7. Field tests across the declared operating design domain.

## Safety planning

Identify hazards, exposed people, severity, likelihood, foreseeable misuse and environmental factors. Define risk controls using a recognized process and applicable current standards for the robot's domain and jurisdiction.

Provide physical emergency stop and energy isolation appropriate to the robot. Establish test barriers, restricted zones, reduced speed/power, safe lifting/support and a spotter where warranted. Verify protective devices before motion testing.

Do not bypass safety devices to complete a test. Stop testing if protective functions, brakes, communications or control integrity are uncertain.

## Test scenarios

Include:
- Startup, shutdown, reset and power interruption.
- Maximum intended payload and representative terrain.
- Sensor occlusion, dropout, noise and stale timestamps.
- Communication loss and high latency.
- Localization loss or confidence degradation.
- Obstacle appearance, moving people and unexpected objects.
- Actuator stall, encoder mismatch, overheating and low battery.
- Emergency stop, protective stop and recovery according to approved procedures.

## Evidence and release

Define pass/fail thresholds before each test. Record robot configuration, software and firmware versions, calibration, battery state, environment, payload, test operator, measured data, deviations and corrective actions.

A release package should include known limitations, ODD, operator instructions, maintenance schedule, recovery steps and rollback plan. Compliance or certification claims require the relevant formal assessment and evidence.
