# ALEXTECH-SKILLS

**Portable, professional skills for AI assistants.**

AlexTech Skills is an open library of reusable, task-oriented instructions designed to help AI assistants perform engineering and business work with consistent methods, technical rigor, and verifiable outputs.

The library covers electronics, embedded systems, microcontroller firmware, and practical engineering workflows, with further domains added through tested, independently reusable skills.

## Goals

- **Portable:** use the open Agent Skills directory convention built around `SKILL.md`.
- **Practical:** define workflows, deliverables, validation steps, and failure handling—not just role-play prompts.
- **Evidence-based:** prefer official datasheets, reference manuals, standards, and vendor documentation.
- **Safe:** identify electrical, thermal, mechanical, cybersecurity, and deployment risks before recommending action.
- **Testable:** include scenarios and acceptance criteria for evaluating skill behavior.

## Repository layout

```text
ALEXTECH-SKILLS/
├── README.md
├── INSTALLATION.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── skills/
│   ├── embedded-systems-engineer/
│   ├── electronics-fundamentals/
│   ├── microcontroller-programming/
│   ├── digital-electronics-logic-design/
│   └── analog-electronics-circuit-design/
│       ├── SKILL.md
│       ├── references/
│       └── evals/
└── .gitignore
```

## Available skills

| Skill | Description | Status |
|---|---|---|
| [Embedded Systems Engineer](skills/embedded-systems-engineer/SKILL.md) | Requirements, architecture, firmware, interfaces, debugging, validation, and technical documentation for embedded systems. | v1.0.1 |\n| [Electronics Fundamentals](skills/electronics-fundamentals/SKILL.md) | Basic electrical circuits, analog electronics, components, measurements, digital logic and safety. | v1.0.0 |\n| [Microcontroller Programming](skills/microcontroller-programming/SKILL.md) | C/C++ firmware, peripherals, registers, interrupts, timers, ADC, communication and debugging. | v1.0.0 |\n| [Digital Electronics & Logic Design](skills/digital-electronics-logic-design/SKILL.md) | Boolean algebra, Karnaugh maps, combinational/sequential circuits, state machines and timing. | v1.0.0 |
| [Analog Electronics & Circuit Design](skills/analog-electronics-circuit-design/SKILL.md) | Semiconductor biasing, operational amplifiers, analog filters, power supplies, oscillators, measurement and safety. | v1.0.0 |
| [PCB Design & Electronic Hardware Engineering](skills/pcb-design-hardware-engineering/SKILL.md) | Schematic capture, footprints, stackup, placement, routing, signal/power integrity, EMC, thermal design, DFM and verification. | v1.0.0 |
| [IoT Systems Engineering](skills/iot-systems-engineering/SKILL.md) | End-to-end IoT architecture, connectivity, MQTT/API messaging, firmware, backend, security, deployment and fleet operations. | v1.0.0 |
| [Industrial Automation & Control Systems](skills/industrial-automation-control-systems/SKILL.md) | PLC programming, instrumentation, motors and drives, PID control, industrial networks, HMI/SCADA, commissioning and functional-safety boundaries. | v1.0.0 |
| [Robotics & Autonomous Systems Engineering](skills/robotics-autonomous-systems-engineering/SKILL.md) | Robot architecture, kinematics, actuation, motion control, sensing, perception, ROS 2, localization, mapping, navigation and validation. | v1.0.0 |
| [Artificial Intelligence & Machine Learning Engineering](skills/artificial-intelligence-machine-learning-engineering/SKILL.md) | ML workflows, deep learning, computer vision, object detection, NLP/LLMs, evaluation, MLOps, Edge AI and TinyML. | v1.0.0 |

## Using a skill

A skill is a folder containing a `SKILL.md` file with YAML frontmatter and Markdown instructions. Copy the skill folder into the skills directory supported by your AI assistant, or upload the folder where the platform supports skill installation. Availability and activation behavior depend on the assistant and its current product version.

The skill is designed to be platform-neutral. It does not assume that the assistant can access a terminal, browse the web, inspect files, or execute code. When tools are unavailable, the assistant must say so and provide instructions the user can run.

## Quality principles

1. Clarify requirements before choosing components or writing firmware.
2. Never invent pinouts, electrical limits, register maps, timing values, or datasheet facts.
3. Separate verified facts, assumptions, and recommendations.
4. Prefer small, testable increments and explicit acceptance criteria.
5. Do not claim hardware has been tested unless actual test evidence is available.
6. Include safe power, grounding, logic-level, current, thermal, and protection considerations.
7. Preserve the user's existing architecture and code unless a change is justified.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing a new skill or changing an existing one.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

## Maintainer

AlexTech — [@sandjongalex](https://github.com/sandjongalex)


## Installation

See [INSTALLATION.md](INSTALLATION.md) for platform-specific instructions for Claude Code, Claude.ai, and eligible ChatGPT/Codex surfaces. Platform availability and import workflows can differ; the guide links to the official documentation and avoids assuming that every account has the same features.

## Skill authoring and references

Each skill should keep its main workflow in `SKILL.md` and place optional detailed material in linked files such as `references/`. The main file must explicitly tell the agent when to read each supporting file. This keeps skills easier to navigate and supports progressive disclosure.

For the current embedded systems skill, supporting references cover:
- [Engineering workflow](skills/embedded-systems-engineer/references/engineering-workflow.md)
- [Hardware validation](skills/embedded-systems-engineer/references/hardware-validation.md)
- [Source quality](skills/embedded-systems-engineer/references/source-quality.md)

Evaluation scenarios are maintained in [cases.md](skills/embedded-systems-engineer/evals/cases.md).


## Learning path

The electronics and embedded skills can be used together as a progressive learning path:

1. **Electronics Fundamentals:** understand voltage, current, components, circuit laws, analog behavior and digital logic.
2. **Microcontroller Programming:** translate those concepts into firmware, configure peripherals and validate signals on real hardware.
3. **Embedded Systems Engineer:** integrate hardware and firmware into a complete, documented and testable system.


## Digital electronics learning path

The digital logic skill deepens the digital topics introduced in Electronics Fundamentals. Use it for Boolean minimization, gate-level architecture, combinational blocks, flip-flops, counters, state machines and timing analysis before implementing the design in firmware or programmable logic.


## Analog electronics learning path

Use [Analog Electronics & Circuit Design](skills/analog-electronics-circuit-design/SKILL.md) for transistor and MOSFET stages, operational-amplifier circuits, active/passive filters, regulators, oscillators and safe analog measurements. It complements Electronics Fundamentals and Digital Electronics & Logic Design.


## PCB design learning path

Use [PCB Design & Electronic Hardware Engineering](skills/pcb-design-hardware-engineering/SKILL.md) to turn validated electronic circuits into manufacturable and testable boards. It covers schematic and library quality, stackup, placement, routing, power integrity, EMC, thermal constraints, manufacturing outputs and hardware bring-up.


## IoT systems learning path

Use [IoT Systems Engineering](skills/iot-systems-engineering/SKILL.md) to connect embedded devices and field equipment to gateways, messaging services, data platforms and dashboards. It addresses connectivity selection, telemetry and command contracts, offline reliability, device identity, OTA updates, backend operations and fleet maintenance.


## Industrial automation learning path

Use [Industrial Automation & Control Systems](skills/industrial-automation-control-systems/SKILL.md) for PLC architecture and programming, industrial instrumentation, motor drives, PID/process control, industrial communications, HMI/SCADA, commissioning and safe engineering boundaries. Combine it with Electronics Fundamentals, Microcontroller Programming, PCB Design and IoT Systems Engineering when projects span field hardware, embedded devices and supervisory platforms.


## Robotics and autonomous systems learning path

Use [Robotics & Autonomous Systems Engineering](skills/robotics-autonomous-systems-engineering/SKILL.md) to integrate mechanics, electronics, embedded control, sensors, kinematics, motion planning, perception, localization and autonomous navigation. Combine it with Microcontroller Programming, Embedded Systems Engineer, PCB Design, IoT Systems Engineering and Industrial Automation when a robot interfaces with real-world equipment or supervisory systems.


## Artificial intelligence and machine learning learning path

Use [Artificial Intelligence & Machine Learning Engineering](skills/artificial-intelligence-machine-learning-engineering/SKILL.md) to frame AI problems, build reliable data pipelines, train and evaluate models, develop computer-vision and language applications, and deploy models responsibly. Combine it with Microcontroller Programming, Embedded Systems Engineer, IoT Systems Engineering and Robotics when AI must run on devices, interact with sensors, or support autonomous systems.
