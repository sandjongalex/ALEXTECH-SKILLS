# Industrial Instrumentation and I/O

## Instrument specification

For each instrument record tag, measured variable, range, units, accuracy, response time, process connection, wetted materials, environment, supply, output, diagnostics and calibration needs. Confirm process pressure, temperature, vibration, ingress protection and hazardous-area requirements.

## Common signal types

- Discrete inputs: dry contact, powered contact, proximity sensor, limit switch and electronic output.
- Discrete outputs: relay, transistor, sourcing or sinking output; verify load type and leakage.
- Analog: 0–10 V, 1–5 V, 4–20 mA and other ranges specified by the equipment.
- Temperature: RTD and thermocouple inputs, including sensor type, lead configuration, cold-junction compensation and wiring.
- Digital field instruments: HART, IO-Link or fieldbus interfaces where supported.

Do not assume a channel supports every signal type. Check input range, impedance, isolation, common reference, resolution, accuracy and wiring requirements.

## 4–20 mA loop engineering

A loop budget must include supply voltage, transmitter minimum operating voltage, receiver burden, cable resistance, barriers/isolators and any other series device. Verify the transmitter has sufficient terminal voltage at maximum loop current.

For a simple linear range:
`EU = LRV + (I - 4 mA) / 16 mA × (URV - LRV)`
where LRV and URV are the configured lower and upper range values. Confirm whether the instrument uses linear, square-root or custom characterization.

Treat under-range, over-range, open circuit and invalid quality as distinct states. Do not silently clamp a fault to a plausible engineering value.

## Wiring and installation

Check polarity, terminal torque, cable type, shielding, segregation from power conductors, grounding strategy and intrinsic-safety or isolation requirements where applicable. Follow instrument and PLC manufacturer wiring diagrams. Avoid creating ground loops by connecting shields indiscriminately at multiple points.

For thermocouples, use the correct extension/compensating cable and polarity. For RTDs, verify 2-, 3- or 4-wire compensation matches the input module and field wiring.

## Calibration and loop checks

A loop check should verify the complete path from field device through marshalling/barrier and I/O channel to the controller tag and HMI display. Confirm:
- Correct tag and channel mapping.
- Polarity and electrical continuity.
- Zero, span and intermediate points.
- Engineering units and scaling.
- Alarm and trip thresholds.
- Sensor fault diagnostics and recovery.
- Correct actuator response where the loop is part of control.

Record as-found/as-left values, reference equipment, calibration date, uncertainty and deviations. Use traceable equipment and site procedures where required.

## Signal quality and diagnostics

Define stale-data thresholds, bad-quality propagation, filtering and plausibility checks. Account for sensor response time and process dynamics before applying filters. Excessive filtering can hide real events or destabilize a control loop.

Do not infer a sensor's accuracy from PLC resolution alone. Include sensor, transmitter, wiring, input module and calibration uncertainty.
