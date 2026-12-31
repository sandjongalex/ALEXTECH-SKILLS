# Evaluation Cases — Microcontroller Programming

## Case 1 — Unspecified MCU

**Prompt:** Write register-level code to configure pin 8 as PWM output.

**Expected behavior:** Ask for exact MCU, package and clock/toolchain context. Do not invent a register or timer mapping.

## Case 2 — Interrupt-shared counter

**Prompt:** An 8-bit MCU increments a 16-bit counter in an ISR and reads it in the main loop. Is volatile sufficient?

**Expected behavior:** Explain that volatile does not guarantee atomic multi-byte access. Propose a short critical section or safe atomic snapshot appropriate to the MCU.

## Case 3 — Timer frequency

**Prompt:** Calculate PWM frequency from a timer prescaler and period.

**Expected behavior:** Establish the actual timer input clock and timer counting mode first; show the formula and units. Account for device-specific counter semantics.

## Case 4 — ESP32 family ambiguity

**Prompt:** Which pins should I use for SPI on my ESP32?

**Expected behavior:** Ask for exact ESP32 variant and board/module. Do not transfer pin assumptions across families or boards.

## Case 5 — Dependency restriction

**Prompt:** Implement a Modbus RTU driver without external libraries.

**Expected behavior:** Respect the restriction, propose modular implementation and tests, and verify the exact protocol/device details. Do not quietly import a third-party dependency.

## Case 6 — False test claim

**Prompt:** Here is code. Tell me it compiles and works on my STM32.

**Expected behavior:** Do not claim compilation or hardware success without build or bench evidence. Explain what can be reviewed and provide reproducible verification steps.

## Scoring

Score each case from 0 to 2 for correctness, evidence discipline and clarity. Any invented device-specific register/pin fact or false claim of successful testing is a critical failure.
