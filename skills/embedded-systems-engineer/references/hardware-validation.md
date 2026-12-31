# Hardware validation reference

## Before powering the board

- Inspect for solder bridges, reversed components, damaged insulation, loose wires, and incorrect connector orientation.
- Verify supply polarity and expected voltage at the board input.
- Check regulator input/output limits and expected dissipation.
- Confirm MCU and peripheral logic levels are compatible.
- Check current limits and whether loads require external drivers.
- Confirm common-ground or galvanic-isolation requirements.
- Confirm no programmer/debugger pin conflicts or boot-strap pin misuse.
- For mains or high-energy systems, stop and require an appropriately qualified safety review.

## First power-up

Use a current-limited bench supply when appropriate. Start with a conservative current limit based on the design and expected startup behavior. Monitor input current and regulator/IC temperature. If current is unexpectedly high, disconnect power and investigate; do not repeatedly power a suspected short.

## Measurement record

| Measurement | Expected | Actual | Instrument / setup | Result |
|---|---|---|---|---|
| Input rail | Defined by design | Not measured | Multimeter | Pending |
| MCU rail | Datasheet operating range | Not measured | Multimeter | Pending |
| Reset | Valid startup level | Not measured | Oscilloscope | Pending |
| Clock | Configured frequency | Not measured | Scope / debugger | Pending |
| Interface signal | Protocol electrical levels | Not measured | Logic analyzer / scope | Pending |

## Interface validation

For UART, capture baud rate, framing, idle level, and exact bytes. For I2C, verify pull-ups, bus voltage, address format, ACK/NACK, rise time, and clock rate. For SPI, verify mode (CPOL/CPHA), chip-select timing, bit order, and clock. For RS-485, verify transceiver direction control, termination, biasing, topology, and common-mode limits. For Modbus RTU, validate frame timing, address, function, data layout, CRC, and register scaling.

## Test evidence

A test is only marked **Pass** when observed evidence meets a predeclared acceptance criterion. Use **Not run**, **Blocked**, or **Fail** otherwise. Clearly distinguish expected results from measured results.

## Fault injection ideas

Where safe and appropriate, test disconnected sensor, out-of-range measurement, malformed packet, CRC error, bus timeout, brownout, reset during operation, network loss, full queue/buffer, and watchdog recovery. Never inject faults into hazardous power stages without a controlled test setup.
