# Analog Power Supplies and Oscillators

## 1. Rectification and filtering

For half-wave, full-wave and bridge rectifiers, identify the source waveform, transformer/source impedance, diode drops, load current and reservoir capacitance. Estimate ripple only under stated assumptions; real ripple depends on conduction angle and source impedance.

Check diode reverse voltage, surge current, transformer regulation, capacitor voltage rating, ripple current and inrush current.

## 2. Linear regulation

For a linear regulator, verify input/output range, dropout at the required current and temperature, output capacitor requirements, stability, current limit and thermal shutdown behavior.

Approximate pass-device dissipation as (P_D approx (V_{in}-V_{out})I_{out}), then include quiescent current and worst-case input/load conditions. Estimate junction temperature from the applicable thermal resistance or impedance and board conditions.

## 3. Switching regulation

For buck, boost and buck-boost converters, calculate duty-cycle range, inductor ripple/current rating, switch and diode/MOSFET stresses, capacitor ripple current, control-loop stability and EMI. Use the controller manufacturer's design equations and reference layout. Do not treat ideal conversion ratios as complete designs.

## 4. References and protection

Check reference accuracy, temperature drift, load regulation, startup and noise. Consider reverse polarity, overvoltage, overcurrent, short-circuit and thermal protection as required by the application.

## 5. Oscillators

Identify oscillator topology and startup mechanism. For RC, LC and crystal oscillators, check loop gain/phase conditions, component tolerances, loading, startup margin, amplitude control and frequency stability. Follow crystal and IC manufacturer load-capacitance and layout guidance.

## 6. Testing

Use a current-limited source for initial power-up where appropriate. Increase load in controlled steps while monitoring input/output voltage, ripple, current and temperature. Test startup, shutdown, load transients and fault response without exceeding component ratings.
