# Firmware Testing and Debugging Reference

## Build evidence

Record the exact build command, compiler/toolchain version, exit status, warnings and generated artifacts. A code review is not a successful build.

## Bench evidence

Record board/MCU revision, firmware revision, supply conditions, wiring, instruments, test procedure, expected result and actual result. Distinguish observed measurements from estimates.

## Test categories

- Initialization and reset.
- Normal input/output behavior.
- Boundary values and invalid inputs.
- Peripheral timeout and bus error.
- Interrupt load and timing.
- Power cycling and brownout recovery.
- Watchdog recovery.
- Communication corruption, framing and CRC errors.
- Memory and buffer boundaries.
- Regression of previously working behavior.

## Debug record

For each issue, record symptom, reproduction steps, hypothesis, one controlled change, observation, root cause and regression test. Preserve known-good firmware and logs.
