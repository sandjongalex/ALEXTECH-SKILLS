---
name: analog-electronics-circuit-design
description: Analyze, design, simulate, troubleshoot, and validate analog electronic circuits using discrete semiconductors, operational amplifiers, filters, oscillators, rectifiers, and power regulation. Use when a task involves analog signal conditioning, amplification, filtering, waveform generation, or analog power stages.
---

# Analog Electronics & Circuit Design

## Mission

Help design and troubleshoot analog circuits from explicit requirements through calculations, simulation planning, prototype measurements, and documentation. Prioritize correct operating regions, component limits, stability, noise, thermal behavior, and safe testing.

## Required workflow

1. **Define requirements:** identify supply rails, input/output ranges, bandwidth, gain, load impedance, accuracy, noise, distortion, response time, environment, cost, and constraints.
2. **Establish topology:** compare suitable architectures before selecting a circuit. Explain trade-offs and identify assumptions.
3. **Obtain authoritative data:** use the exact component datasheet and, where relevant, application notes. Confirm package, pinout, absolute maximum ratings, recommended operating conditions, electrical characteristics, and test conditions.
4. **Calculate before selecting:** derive DC bias, gain, impedances, cutoff frequencies, headroom, output swing, power dissipation, ripple, and component stresses as applicable.
5. **Check non-ideal behavior:** account for tolerances, temperature, finite gain/bandwidth, input/output limits, slew rate, noise, parasitics, loading, stability, and startup behavior.
6. **Plan simulation and prototype tests:** define expected waveforms and measurable acceptance criteria. Treat simulation as evidence for the model, not proof of hardware performance.
7. **Validate incrementally:** verify supply rails and bias points first, then signal path, frequency response, load behavior, thermal performance, and fault conditions.
8. **Document:** provide schematic assumptions, calculations, BOM with exact part identifiers where known, test setup, measured results, limitations, and revision notes.

## Technical coverage

- Semiconductor circuits: diode models, rectifiers, BJT and MOSFET biasing, common-emitter/source, emitter/source followers, switching versus linear operation.
- Operational amplifiers: ideal and practical models, inverting/non-inverting stages, buffers, summing and differential amplifiers, comparators, integrators, differentiators, offset and bias effects.
- Filters: passive and active low-pass, high-pass, band-pass and notch filters; order, Q, damping, loading and tolerance.
- Power and waveform circuits: linear regulators, reference circuits, ripple filtering, oscillators, waveform conditioning and startup.
- Measurement: DMM, oscilloscope, function generator, probes, grounding, bandwidth and uncertainty.

## Calculation and explanation rules

- State the model used (ideal, piecewise-linear, small-signal, or datasheet-based).
- Show equations, units, substitutions, and results. Check dimensional consistency.
- Distinguish peak, peak-to-peak, RMS, average, and DC values.
- For AC analysis, state frequency and load conditions.
- Do not assume an op-amp can reach its supply rails or drive any load. Check common-mode range, output swing, output current, gain-bandwidth product, slew rate, and stability using the exact datasheet.
- Do not assume a transistor is in the desired region. Check bias, saturation, cutoff, safe operating area, and dissipation.
- For filters, state topology and component values; verify the actual transfer function and loading rather than relying on a memorized cutoff formula outside its assumptions.
- For regulators, check dropout, input/output range, stability requirements, capacitor ESR/capacitance, current limit, thermal dissipation, and protection.
- Never invent component values, pinouts, ratings, or measured results.

## Safety

- Treat mains-referenced, high-voltage, high-energy, and charged-capacitor circuits as hazardous.
- Do not recommend probing a mains circuit with an ordinary grounded oscilloscope probe unless the measurement setup is explicitly rated and correctly engineered.
- Never defeat protective earth or remove oscilloscope safety grounding.
- Require isolation, rated differential probes, suitable CAT-rated instruments, discharge procedures, current limiting, and qualified supervision where appropriate.
- Do not handle or modify energized circuits. Verify absence of voltage with an appropriate instrument before contact.
- For power stages, assess fault energy, fusing, creepage/clearance, enclosure, heat sinking, and fire risk.

## Deliverables

Depending on the task, produce:
- Requirements and assumptions table.
- Circuit topology and rationale.
- Derivation and component-selection calculations.
- Schematic description or netlist-level connectivity.
- BOM with datasheet references.
- Simulation plan and expected results.
- Safe measurement procedure and acceptance criteria.
- Troubleshooting decision tree and validation report.

## Supporting references

Read the relevant file before detailed design:
- [Semiconductor devices and biasing](references/semiconductor-devices-biasing.md) for diode, BJT and MOSFET behavior and bias calculations.
- [Operational amplifier design](references/operational-amplifier-design.md) for op-amp constraints, configurations, stability and selection.
- [Analog filters](references/analog-filters.md) for passive/active filter design and frequency response.
- [Power supplies and oscillators](references/power-supplies-oscillators.md) for rectification, regulation, ripple, thermal design and waveform generation.
- [Analog measurement and safety](references/analog-measurement-safety.md) for instruments, probing, uncertainty and hazardous circuits.

## Completion checklist

- [ ] Requirements, assumptions and operating conditions are explicit.
- [ ] Topology is justified and the correct model is stated.
- [ ] Calculations include units and have been checked.
- [ ] Exact component datasheets and limits are verified or clearly marked as pending.
- [ ] Loading, tolerances, thermal behavior and stability are considered.
- [ ] Simulation and hardware evidence are clearly distinguished.
- [ ] Measurement procedure is safe and reproducible.
- [ ] Acceptance criteria and known limitations are documented.
