# EMC, RF and High-Voltage PCB Layout

## 1. EMC fundamentals

Control emissions and susceptibility by managing current loops, edge rates, return paths, filtering, cable interfaces, shielding and enclosure bonding. A ground plane alone does not guarantee EMC performance.

Identify noisy sources (switching regulators, clocks, fast GPIO, motor drivers) and sensitive victims (high-impedance analog inputs, references, RF front ends). Reduce coupling at the source and along the coupling path.

## 2. Cable and connector interfaces

Treat external cables as potential antennas and transient entry paths. Review ESD, EFT/surge exposure as relevant, common-mode current, connector shield termination, protection placement and filter return paths. Choose protection devices for the interface voltage, capacitance, clamping behavior and expected pulse.

## 3. RF layout

RF design depends on frequency, stackup, dielectric properties, trace geometry, ground reference, connector launch, antenna type and surrounding enclosure. Use manufacturer reference layouts and validated impedance calculations. Keep RF feed paths short and continuous, avoid stubs, and respect antenna keepout requirements.

Do not claim a trace has a specific impedance without the actual stackup and calculation or field-solver evidence.

## 4. High-voltage and isolation

Creepage and clearance depend on working voltage, transient overvoltage, insulation category, pollution degree, material group, altitude, coating and applicable product standard. Do not use a universal spacing number.

Identify isolation domains, barriers, slots, component ratings and test requirements. Obtain qualified review for mains and hazardous-energy designs. Keep copper, silkscreen, mounting hardware and test points outside required isolation regions.

## 5. Safety and compliance

Determine the product category and applicable standards before layout. Standards and regulatory requirements vary by jurisdiction and application. Do not claim compliance based only on visual inspection or DRC.

## 6. Validation

Use appropriate pre-compliance methods for emissions and immunity where needed. Record test setup, cable configuration, enclosure, operating modes and failures. Treat a successful informal bench test as limited evidence, not certification.
