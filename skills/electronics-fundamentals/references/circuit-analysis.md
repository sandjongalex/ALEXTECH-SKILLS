# Circuit Analysis Reference

## Recommended analysis sequence

1. Identify nodes, branches, sources, loads and reference ground.
2. Mark known voltages, currents, component values and polarities.
3. State whether the circuit is DC, AC steady state or transient.
4. Choose the simplest valid method: series/parallel reduction, node voltage, mesh current, source transformation or equivalent circuit.
5. Solve symbolically where practical, then substitute values with units.
6. Check power balance and limiting cases.

## Essential relations

- Ohm's law: V = R I.
- Electrical power: P = V I = I²R = V²/R for a resistive element.
- Charge and capacitance: Q = C V.
- Capacitor current: i = C (dv/dt).
- Inductor voltage: v = L (di/dt).
- Series resistors: R_eq = sum(R_i).
- Parallel resistors: 1/R_eq = sum(1/R_i).
- Ideal voltage divider: V_out = V_in × R_bottom/(R_top + R_bottom), provided loading is negligible or included.
- RC time constant: tau = R C.
- RL time constant: tau = L/R for a simple series RL response.

## AC quantities

- Sinusoid: v(t) = V_peak sin(2 pi f t + phase).
- For a pure sine wave: V_rms = V_peak/sqrt(2).
- Peak-to-peak: V_pp = 2 V_peak for a zero-centered sine.
- Frequency and period: f = 1/T.
- For AC power, distinguish real power, apparent power and power factor. Do not apply P=V_rms I_rms as real power unless the load conditions justify it.

## Sanity checks

- Voltage drops around a closed loop must satisfy Kirchhoff's voltage law.
- Currents entering/leaving a node must satisfy Kirchhoff's current law.
- Source power and absorbed power should balance within sign convention and losses.
- Resistor dissipation must be compared with its rated power and derating.
- Check that no calculated voltage exceeds the source or component limits without an identified mechanism.
- Confirm whether a divider or measurement instrument loads the circuit.
