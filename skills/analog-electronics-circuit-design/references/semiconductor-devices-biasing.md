# Semiconductor Devices and Biasing

## 1. Diodes

A diode conducts according to its forward characteristic, not as a perfect one-way switch. For first estimates, a constant forward-drop model may be useful, but the forward voltage depends on current, temperature, and device type. Use the datasheet curve for design.

Check:
- Forward current and repetitive peak current.
- Reverse voltage and transient margin.
- Forward power dissipation and thermal resistance.
- Reverse recovery where switching frequency matters.
- Leakage current and temperature dependence.

For rectifiers, calculate peak inverse voltage, conduction intervals, transformer or source impedance, capacitor charging pulses, and diode heating.

## 2. BJT operating regions

A BJT may operate in cutoff, forward-active, or saturation. For a common-emitter amplifier, establish a stable quiescent point before calculating small-signal gain.

A practical workflow:
1. Identify NPN/PNP type and exact device.
2. Choose supply, target collector current, and a usable collector-emitter voltage.
3. Calculate the bias network and emitter resistance.
4. Check base current using a conservative forced gain where appropriate; do not rely on a typical hFE as a guaranteed value.
5. Check power dissipation, voltage/current ratings, safe operating area, and thermal conditions.
6. Estimate small-signal parameters at the chosen current and temperature.
7. Verify clipping margin and load effects.

The small-signal transconductance approximation is (g_m approx I_C/V_T), with (V_T) near 25.9 mV at room temperature. State the temperature assumption and model.

## 3. MOSFET operation

Distinguish enhancement/depletion mode and N-channel/P-channel devices. A MOSFET's threshold voltage does not mean it is fully enhanced. For low-loss switching, use the specified RDS(on) at a gate voltage that the circuit can actually provide.

Check:
- VDS, VGS and transient limits.
- RDS(on) at the relevant gate voltage and temperature.
- Gate charge and switching losses.
- SOA, avalanche rating where relevant, and thermal impedance.
- Body diode behavior and reverse recovery.
- Gate drive voltage, current, resistor and pull-down strategy.

For linear operation, use the DC SOA and thermal data; switching ratings alone are insufficient.

## 4. Bias stability

Bias networks must tolerate device spread, supply variation and temperature. Explain whether the design uses emitter/source degeneration, feedback, current mirrors, or another stabilizing mechanism. Evaluate worst-case conditions rather than a single nominal point.

## 5. Evidence and design notes

Use the exact manufacturer's datasheet for pin configuration and ratings. Record the manufacturer, full part number, package, document revision, and relevant table/figure. If these are unavailable, mark the selection provisional rather than guessing.
