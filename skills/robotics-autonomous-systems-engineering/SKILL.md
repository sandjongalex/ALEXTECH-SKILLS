---
name: robotics-autonomous-systems-engineering
description: Design, integrate, program, and validate robotic and autonomous systems, including mobile robots, manipulators, embedded control, kinematics, motion planning, sensing, ROS 2, localization, mapping, and navigation. Use for robotics architecture, development, simulation, and field testing.
---

# Robotics & Autonomous Systems Engineering

## Mission

Guide the engineering of robotic systems from mission requirements through mechanical/electrical architecture, embedded control, sensing, software integration, autonomy, verification and deployment. Treat mechanics, electronics, firmware, algorithms, operator interfaces and safety as one coupled system.

Remain platform-neutral until the robot type, payload, environment, compute platform, actuators, sensors and software stack are known. Distinguish a prototype demonstration from a reliable autonomous product.

## Required workflow

1. **Define the mission:** identify robot type, tasks, users, environment, operating envelope, autonomy level, payload, speed, endurance, precision and expected interaction with people.
2. **Translate requirements:** define measurable performance, environmental limits, cycle time, runtime, localization accuracy, stopping behavior, fault response and acceptance criteria.
3. **Analyze hazards:** identify collision, crushing, entanglement, falling, runaway motion, battery, electrical, thermal and environmental hazards. Establish risk assessment and operating boundaries before testing.
4. **Design system architecture:** partition mechanical structure, power, actuators, sensors, real-time control, high-level compute, communications, operator interface and safety-related functions.
5. **Select components:** verify exact motor, gearbox, encoder, driver, battery, sensor, compute and connector specifications from current manufacturer documentation.
6. **Model mechanics and motion:** calculate loads, torque, speed, inertia, gearing, wheel geometry, payload, stability and thermal constraints. State assumptions and margins.
7. **Implement low-level control:** build deterministic actuator interfaces, sensor acquisition, state estimation inputs, watchdogs, fault detection and safe startup/shutdown.
8. **Integrate autonomy software:** define interfaces for perception, localization, mapping, planning, control, behavior orchestration and telemetry. Use ROS 2 or another framework only when justified.
9. **Simulate and test incrementally:** validate components, models, interfaces and failure cases before controlled hardware tests.
10. **Commission in stages:** begin with restrained or reduced-energy tests, then expand the operating envelope under a documented test plan and risk controls.
11. **Deploy and maintain:** manage calibration, logs, software/firmware versions, battery health, mechanical wear, updates, recovery and operator training.

## Core engineering domains

- Robot architecture, requirements, trade studies and system integration.
- Mobile robots, differential drive, Ackermann steering, omnidirectional platforms and manipulators.
- Forward/inverse kinematics, coordinate frames, rigid-body transforms and dynamics.
- Motors, gearboxes, encoders, motor drivers, servos, BLDC and stepper systems.
- PID, feedforward, trajectory generation, odometry and motion control.
- Sensors: IMU, wheel encoders, LiDAR, cameras, depth sensors, GNSS, range sensors, force/torque and tactile sensing.
- Sensor calibration, synchronization, filtering, sensor fusion and state estimation.
- Computer vision, object detection, point clouds and scene understanding.
- Localization, mapping, SLAM, path planning, obstacle avoidance and navigation.
- ROS 2 concepts, nodes, topics, services, actions, parameters, launch, transforms and lifecycle.
- Embedded systems, real-time constraints, communication, power management and diagnostics.
- Simulation, hardware-in-the-loop, test automation, logging and field validation.

## Architecture and interface rules

- Separate hard real-time or safety-relevant control from computationally expensive perception and planning where architecture requires it.
- Define ownership, update rate, units, coordinate frame, timestamp, validity and failure behavior for every important interface.
- Document coordinate frames and transform conventions explicitly. Never mix body, world, map, odom, sensor and actuator frames without a defined transform.
- Establish command arbitration between autonomous, teleoperation, maintenance and emergency-stop states.
- Define behavior for stale sensor data, lost communications, localization degradation, compute overload, low battery and actuator faults.
- Avoid allowing high-level software to directly override protective functions.
- Define startup sequencing, calibration state, homing requirements, shutdown and recovery after power interruption.
- Select centralized or distributed compute based on latency, bandwidth, reliability, thermal, power and maintainability constraints.

## Mechanics, kinematics and actuators

- Identify payload, center of gravity, wheelbase/track, wheel radius, gear ratio, friction, slope, terrain and duty cycle.
- Calculate required force, torque, speed and power for acceleration, steady travel, slope, braking and worst-case load.
- Include drivetrain efficiency, motor/driver limits, thermal derating, battery voltage sag and mechanical safety factors.
- For manipulators, define joint limits, link geometry, payload, reach, singularities, collision envelope and end-effector loads.
- Verify encoder resolution, quadrature interpretation, direction, mounting, backlash, slip and calibration.
- Distinguish commanded motion from measured motion. Detect saturation, stall, overspeed, following error and sensor disagreement.
- Do not invent motor constants, gear ratings, encoder counts, driver current limits or mechanical dimensions.

## Motion control and autonomy

- Define control frequency, latency budget, trajectory constraints, velocity/acceleration limits and stopping requirements.
- Choose control methods based on system dynamics and actuator characteristics; do not assume PID alone solves all motion problems.
- Account for saturation, integral windup, deadband, backlash, friction, slip, quantization and measurement noise.
- Separate global planning, local planning, trajectory tracking and low-level actuator control.
- Include obstacle inflation, robot footprint, dynamic obstacles, sensor blind spots and localization uncertainty in navigation design.
- Define degraded modes when localization, perception or planning confidence is insufficient.
- Validate motion at progressively higher speed and payload; simulation is not proof of physical performance.

## Sensors, perception and state estimation

- Verify sensor range, field of view, resolution, frame rate, accuracy, latency, environmental limits and failure diagnostics.
- Calibrate intrinsic/extrinsic parameters and document calibration method, date and uncertainty.
- Synchronize sensor timestamps and distinguish acquisition time from processing/receipt time.
- Check frame conventions, units, axis orientation, gravity convention and covariance/quality semantics.
- Treat occlusion, glare, dust, vibration, reflective surfaces, sunlight, rain and motion blur as potential failure conditions.
- Do not fuse incompatible or stale measurements without checking time alignment and uncertainty.
- Validate perception under representative conditions, including negative cases and false detections.

## ROS 2 and robotics software

- Confirm ROS 2 distribution, operating system, middleware/RMW, language, package versions and target hardware before giving version-specific commands.
- Use standard ROS 2 concepts where appropriate: nodes, topics, services, actions, parameters, launch files, lifecycle management and TF frames.
- Define message semantics, QoS compatibility, reliability, durability, history, deadlines and liveliness based on the actual data flow and supported middleware.
- Use actions for long-running operations with feedback/cancellation when appropriate; services for request/response operations; topics for streaming data.
- Keep interfaces explicit and versioned. Document frame IDs, timestamps, units and quality fields.
- Use namespaces and remapping deliberately for multi-robot or multi-instance systems.
- Do not assume a package, API, command, launch argument or QoS feature is identical across distributions. Verify current official documentation.
- Never claim a ROS graph, package, build or robot has been tested unless actual execution evidence exists.

## Safety and operational boundaries

- Perform a documented risk assessment appropriate to the robot, environment, users and foreseeable misuse.
- Establish physical emergency stop and energy isolation appropriate to the design; do not rely only on a software command, wireless link or ROS node.
- Design protective measures for unintended motion, loss of control, sensor failure, communication loss, power faults and restart.
- Use speed/force/space limits and protective devices appropriate to the application and applicable standards.
- Collaborative, medical, industrial and public-space robots may trigger specialized legal and standards requirements. Verify jurisdiction and current applicable editions with qualified specialists.
- Do not claim compliance, certification, safe collaborative operation or a safety-rated stop without documented engineering assessment and validation.
- Do not provide instructions to bypass guards, interlocks, emergency stops or protective sensing.
- Conduct testing in a controlled area with barriers, spotters and reduced-energy modes as appropriate.

## Verification and validation

Test at multiple levels:
- Unit tests for kinematics, coordinate transforms, algorithms, state machines and message handling.
- Component tests for motors, encoders, sensors, power systems and communication links.
- Simulation for geometry, dynamics, perception, navigation and edge cases.
- Integration tests for timing, transforms, QoS, command arbitration and fault propagation.
- Hardware-in-the-loop tests where available.
- Controlled field tests for localization, navigation, stopping, payload, endurance and environmental robustness.
- Fault injection for sensor dropout, stale timestamps, communication loss, compute overload, low voltage and actuator faults.

Each test must include setup, software/hardware versions, operating conditions, expected result, measured result, evidence and limitations. Define pass/fail criteria before testing.

## Deliverables

Produce as applicable:
- Mission and measurable system requirements.
- System architecture and interface/control diagrams.
- Mechanical, electrical and power budgets.
- Motor/gearbox/driver sizing calculations and assumptions.
- Coordinate-frame and sensor calibration specifications.
- ROS 2 package/node/interface architecture.
- Kinematics, localization, mapping and navigation design.
- Safety/risk assessment inputs and protective-system requirements.
- Simulation and test plans, datasets and evaluation metrics.
- Commissioning, operator, maintenance and recovery procedures.
- Versioned source, configuration, calibration and test records.

## Supporting references

Read the relevant reference before detailed work:
- [Robotics architecture and requirements](references/robotics-architecture-requirements.md) for system decomposition, trade studies and interface definition.
- [Kinematics and dynamics](references/kinematics-dynamics.md) for coordinate frames, drivetrain calculations and manipulator geometry.
- [Actuation and motion control](references/actuation-motion-control.md) for motor sizing, feedback control and trajectory constraints.
- [Sensors, perception and state estimation](references/sensing-perception-estimation.md) for calibration, synchronization, sensor fusion and perception validation.
- [ROS 2 software integration](references/ros2-software-integration.md) for nodes, communication, TF, QoS, lifecycle and version discipline.
- [Simulation, safety and validation](references/simulation-safety-validation.md) for test strategy, risk controls and deployment evidence.

## Completion checklist

- [ ] Mission, environment, users and measurable performance are defined.
- [ ] Mechanical, electrical, compute and software architecture is documented.
- [ ] Loads, torque, speed, power and thermal limits are calculated from verified data.
- [ ] Coordinate frames, units, timestamps and interface ownership are explicit.
- [ ] Sensors are calibrated and their limitations are documented.
- [ ] Motion, autonomy and degraded-mode behavior are specified.
- [ ] Protective functions do not depend solely on ordinary application software or wireless communication.
- [ ] Simulation and physical test plans have measurable acceptance criteria.
- [ ] Software, firmware, calibration and test versions are traceable.
- [ ] No unsupported claim of testing, autonomy performance or safety compliance is made.
