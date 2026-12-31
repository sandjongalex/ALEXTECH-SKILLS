# PCB Stackup, Placement and Routing

## 1. Stackup definition

Define the layer count and order with the fabricator and, for controlled impedance, the PCB manufacturer or a qualified field solver. Required inputs include board thickness, copper weights, dielectric materials and thicknesses, solder mask, reference planes and target impedance.

Do not assume a generic four-layer stackup will meet a target impedance. Material properties and actual fabrication geometry matter.

## 2. Placement priorities

Place in this order, adapting to the design:
1. Board outline, mounting holes, connectors and mechanical constraints.
2. Critical power components and high-current paths.
3. Decoupling capacitors close to the relevant power pins with a low-inductance connection.
4. Timing-critical, high-speed, RF and sensitive analog components.
5. MCU, memory, clock sources and interface components.
6. Remaining support circuitry and test points.

Keep noisy switching nodes away from sensitive analog and RF inputs. Follow the reference layout for switching regulators and high-speed interfaces where available.

## 3. Return-current paths

High-frequency return current tends to follow a path of low impedance, often closely coupled to the signal path on a reference plane. Preserve continuous reference planes beneath critical signals where practical.

A plane split, slot, connector transition or layer change can force a return-current detour. Review the complete signal and return path, including reference transitions and stitching vias.

## 4. Routing constraints

- Route critical nets before ordinary GPIO and low-speed signals.
- Define width, clearance, length, impedance, pair gap, skew and via constraints from electrical and manufacturing requirements.
- Keep differential pairs coupled and consistent through bends, vias and connector launches; follow the interface specification and stackup.
- Avoid stubs and unnecessary layer transitions on fast edges.
- Do not assume equal trace lengths guarantee timing; calculate skew budget and account for package, connector and propagation differences.
- Separate noisy switching currents from sensitive signal paths by architecture and return-path planning, not merely by visual spacing.

## 5. Vias and copper pours

Choose via dimensions and aspect ratio within fabricator capability. Consider via inductance, current capacity, thermal relief, drill registration and plating.

Copper pours should have a clear net assignment and connection strategy. Use stitching vias where they provide a defined return or shielding benefit. Inspect isolated copper islands and thermal-relief effects.

## 6. Review

Inspect all critical nets in 2D and 3D. Check layer transitions, reference continuity, connector pin order, keepouts, silkscreen, solder mask, test access and mechanical fit.
