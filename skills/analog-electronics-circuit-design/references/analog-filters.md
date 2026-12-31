# Analog Filters

## 1. Requirements

Define filter type, passband, stopband, cutoff or corner frequencies, passband ripple, stopband attenuation, phase/group-delay constraints, source/load impedance and signal amplitude.

## 2. First-order passive RC

For an unloaded first-order RC low-pass or high-pass network, the corner frequency is (f_c=1/(2pi RC)). This result assumes the simple topology and ideal source/load conditions. Include source resistance and load impedance when they are significant.

For RL and RLC networks, derive the transfer function for the actual topology rather than substituting a memorized formula.

## 3. Active filters

Active filters combine resistors, capacitors and an amplifier. Common families include Sallen-Key and multiple-feedback structures. Select topology based on gain, Q, component sensitivity, noise, impedance and op-amp requirements.

For a second-order response, identify natural frequency and damping/Q. Do not select component values from a table without checking the exact transfer function and amplifier limitations.

## 4. Higher-order responses

Butterworth, Bessel and Chebyshev responses trade passband flatness, phase/group delay and transition sharpness. Explain why a response family is appropriate for the application.

A higher-order filter can be implemented as cascaded first- or second-order sections. Check section ordering, gain distribution, dynamic range and component tolerances.

## 5. Real-world effects

Consider:
- Resistor and capacitor tolerances and temperature coefficients.
- Capacitor dielectric, leakage and voltage dependence.
- Op-amp GBW, slew rate, noise and output swing.
- Source/load impedance and inter-stage loading.
- PCB parasitics, grounding and electromagnetic interference.

## 6. Verification

Plot or calculate magnitude and phase response. Simulate nominal and tolerance corners where possible. On hardware, sweep frequency with a known source and measure gain, phase where required, noise and clipping. Record instrument settings and loading.
