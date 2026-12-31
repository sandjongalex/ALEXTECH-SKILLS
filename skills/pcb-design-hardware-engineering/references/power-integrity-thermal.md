# PCB Power Integrity and Thermal Design

## 1. Power distribution

For each rail, record nominal/minimum/maximum voltage, steady and transient current, startup behavior, allowable ripple, load-step response and protection requirements.

Estimate conductor voltage drop and heating using actual copper geometry and operating conditions. A trace-width calculator is an estimate, not a substitute for thermal validation or fabricator constraints.

## 2. Decoupling

Use the IC manufacturer's recommended capacitor values and placement guidance as the starting point. A capacitor is only effective when its connection loop has sufficiently low impedance over the frequency range of interest.

Consider:
- Capacitor technology, package, bias derating and tolerance.
- ESR, ESL and self-resonant behavior.
- Power/ground via placement and loop area.
- Bulk capacitance and load transient requirements.
- Regulator stability and output capacitor requirements.

Do not place decoupling capacitors by a universal distance rule alone; inspect the actual current loop and reference layout.

## 3. High-current paths

Check connector, fuse, switch, shunt, copper, via and plane current capacity. Include transient current, fault current, voltage drop and temperature rise. Use parallel vias or wider copper only after verifying current sharing and fabrication limits.

Kelvin connections may be required for current-sense resistors and precision measurements. Route sense connections so load current does not create unwanted voltage error.

## 4. Thermal management

Identify heat sources and calculate worst-case dissipation. Estimate junction temperature using the correct package thermal data and realistic board copper, airflow, enclosure and ambient conditions.

Use copper spreading, thermal vias, heatsinks or airflow where justified. Check component spacing, nearby temperature-sensitive parts and enclosure temperatures.

## 5. Power sequencing and faults

Review startup, brownout, reverse polarity, overvoltage, overcurrent, short circuit, inrush, inductive kick and hot-plug conditions. Check whether protection devices and copper paths can withstand the expected fault energy.

## 6. Verification

Measure rail voltage at the load, ripple, startup, load-step response, current and component temperature. Use a suitable probe setup and document bandwidth, grounding and measurement points.
