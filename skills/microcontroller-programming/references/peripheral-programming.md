# Peripheral Programming Reference

## GPIO

Confirm pin mode, direction, output type, pull-up/down, alternate function, reset state, electrical limits and board-level connections. Verify the exact pin mapping for the MCU package.

## Timers and PWM

Determine timer clock, prescaler, counter width, auto-reload/period, compare value, alignment mode and update behavior. Calculate the resulting frequency and duty cycle from the actual timer clock. Check preload and synchronization behavior where applicable.

## Interrupts

Identify vector, priority, trigger condition, flag-clearing semantics and worst-case latency. Keep handlers short. Use atomic access or critical sections for shared state where required. Do not assume volatile guarantees atomic operations.

## ADC

Verify resolution, reference voltage, input range, sampling time, source impedance, conversion timing, calibration and channel mapping. Explain quantization and scaling; do not assume full-scale code maps to an ideal voltage without checking the device.

## UART, I2C and SPI

UART: baud-rate source/error, frame format, parity, stop bits and flow control.

I2C: bus voltage, pull-ups, addressing mode, speed, capacitance, clock stretching and error recovery.

SPI: mode (CPOL/CPHA), clock rate, bit order, chip-select timing and transfer length.

## DMA

Verify request mapping, channel/stream availability, alignment, transfer width, buffer lifetime, cache coherency where relevant and completion/error handling.

## Register programming

Use exact device documentation. Check whether a register is read/write, read-only, write-one-to-clear, write-zero-to-clear or has side effects. Preserve unrelated bits and avoid unsafe read-modify-write sequences.
