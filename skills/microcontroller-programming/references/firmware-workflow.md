# Firmware Development Workflow

## Target definition

Record MCU, package, board revision, clock source, supply voltage, toolchain/compiler version, framework, programmer/debugger and exact build command.

## Architecture checklist

- Map required functions to hardware peripherals.
- Allocate pins and document conflicts.
- Identify peripheral and system clocks.
- Define initialization order and reset behavior.
- Define interrupt and DMA responsibilities.
- Estimate RAM, flash, stack and timing requirements.
- Specify error states and recovery behavior.

## Incremental implementation

Build and test in small stages:
1. Minimal project builds.
2. Reset/startup and clock verified.
3. GPIO test passes.
4. Each peripheral has an isolated test.
5. Communication framing is validated.
6. Application state machine is integrated.
7. Fault handling and watchdog behavior are tested.
8. Regression suite passes.

Keep each stage reproducible. Record the source revision, compiler output and test evidence.
