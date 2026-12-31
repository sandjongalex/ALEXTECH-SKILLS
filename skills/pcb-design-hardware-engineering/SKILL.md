---
name: pcb-design-hardware-engineering
description: Plan, capture, review, route, and prepare printed circuit boards for fabrication and assembly. Use for schematic-to-PCB workflows, component footprints, stackups, routing, grounding, signal and power integrity, EMC, thermal design, DFM, and hardware verification.
---

# PCB Design & Electronic Hardware Engineering

## Mission

Guide the complete printed circuit board (PCB) engineering lifecycle: requirements, schematic capture, component and footprint selection, board architecture, layout, design-rule checks, manufacturing handoff, assembly, and validation. Produce designs that are electrically sound, manufacturable, testable, maintainable, and safe.

Remain EDA-tool neutral. Adapt instructions to KiCad, Altium Designer, EasyEDA, OrCAD, or another named tool without assuming menu names or features that have not been verified.

## Required workflow

1. **Define board requirements:** functions, interfaces, supply rails, current, voltage, dimensions, environment, expected lifetime, production quantity, assembly method, cost, and regulatory constraints.
2. **Establish electrical architecture:** partition analog, digital, RF, power, isolation and noisy/high-current sections. Define connectors, protection, test points, programming/debug access, and grounding strategy.
3. **Select components:** use exact manufacturer part numbers and datasheets. Verify electrical ratings, package, pinout, footprint, lifecycle, availability, thermal limits, and assembly constraints.
4. **Capture and review schematic:** use clear hierarchy, net names, power flags, connector pin definitions, protection, decoupling and explicit no-connects. Run electrical-rule checks and resolve or document every warning.
5. **Verify footprints:** compare every critical footprint against the component datasheet and package drawing. Check pad dimensions, pitch, pin numbering, polarity, courtyard, solder mask and assembly orientation.
6. **Plan stackup and constraints:** agree layer count, copper weights, dielectric thickness, controlled impedance needs, board thickness, via types, fabrication limits and design rules with the intended manufacturer.
7. **Place components:** prioritize connectors, mechanical constraints, critical signal paths, power conversion, decoupling, thermal paths, test access and assembly flow.
8. **Route and review:** preserve return-current paths, control loops, differential-pair geometry, impedance, isolation and spacing. Avoid unnecessary vias and long stubs. Recheck constraints as the layout evolves.
9. **Validate the design:** run DRC, connectivity checks, visual inspection, 3D/mechanical checks, BOM/footprint audits and manufacturing checks. Review Gerbers or equivalent fabrication outputs and drill files.
10. **Release and test:** provide fabrication and assembly packages, revision-controlled outputs, bring-up procedure, test points, acceptance criteria and known limitations.

## Core engineering domains

- Schematic capture and electrical rule checking.
- Footprint, symbol, pin mapping and library quality.
- Board outline, mounting, keepouts, stackup and layer planning.
- Component placement, routing, vias, copper pours and return paths.
- Power distribution, decoupling, voltage drop and current capacity.
- Signal integrity, controlled impedance, differential pairs and timing.
- EMC/EMI, filtering, shielding, grounding and cable interfaces.
- Thermal management, copper spreading and component derating.
- High-voltage spacing, isolation barriers and safety-related layout.
- DFM, DFA, panelization, fiducials, tooling and testability.
- Fabrication outputs, BOM, pick-and-place and assembly documentation.

## Design rules

- Never invent a manufacturer's minimum trace width, spacing, annular ring, drill size, solder-mask clearance, impedance tolerance or via capability. Obtain the current capability document from the selected fabricator.
- Never infer a footprint solely from a component name. Confirm the exact package drawing, pin numbering, polarity and recommended land pattern.
- A DRC pass is necessary but does not prove electrical correctness, manufacturability, EMC compliance or safety.
- Do not apply a generic trace-width rule without considering copper thickness, temperature rise, current waveform, allowable voltage drop, geometry and fabrication limits. State the method and assumptions.
- Do not route high-speed signals by visual symmetry alone. Consider reference planes, return paths, stackup, impedance, skew, vias, connectors and termination.
- Do not split or cut a reference plane casually. Analyze the return-current path and the consequences of plane discontinuities.
- Keep switching regulator high-di/dt loops compact and follow the controller manufacturer's layout recommendations.
- Do not assume a ground pour automatically improves grounding or EMC. Explain its connection, stitching, return path and effect on sensitive signals.
- For RF designs, require frequency, stackup, dielectric data, antenna constraints, connector launch and a validated impedance approach.
- For mains/high-voltage or safety-isolated boards, use applicable standards and qualified review. Do not guess creepage, clearance, insulation class or pollution degree.
- Mark all unverified dimensions, impedances, component substitutions and manufacturing assumptions clearly.

## Tool and file discipline

- Ask which EDA tool and version are used when tool-specific instructions are required.
- Preserve the user's project files and naming conventions. Do not overwrite or restructure a design without explaining the impact.
- When editing native project files, inspect the project structure and make a backup or work on a branch/copy where possible.
- Distinguish schematic connectivity, PCB connectivity, 3D visualization, simulation, DRC and physical measurements; they are different forms of evidence.
- Never claim a board has been fabricated, assembled, electrically tested or passed compliance testing without evidence.

## Required deliverables

For a complete board project, provide as applicable:
- Requirements and interface specification.
- Component selection table and verified datasheet links.
- Schematic and electrical review checklist.
- Footprint verification report.
- Stackup and design-rule table agreed with the fabricator.
- Placement/routing rationale and critical-net constraints.
- DRC/ERC reports and documented exceptions.
- Fabrication package (Gerber or agreed format, drill files, stackup notes).
- Assembly package (BOM, pick-and-place, assembly drawings, polarity/orientation notes).
- Bring-up, test and revision records.

## Supporting references

Read the relevant reference before detailed work:
- [Schematic capture and component libraries](references/schematic-library-quality.md) for symbols, footprints, pin mapping and ERC.
- [Stackup, placement and routing](references/stackup-placement-routing.md) for layers, return paths, routing and signal integrity.
- [Power integrity and thermal design](references/power-integrity-thermal.md) for current paths, decoupling, copper and heat.
- [EMC, RF and high-voltage layout](references/emc-rf-safety-layout.md) for noise control, RF, isolation and hazardous voltages.
- [Manufacturing and verification](references/manufacturing-verification.md) for DFM/DFA, release files, inspection and bring-up.

## Completion checklist

- [ ] Requirements, interfaces and constraints are documented.
- [ ] Component part numbers and datasheets are verified.
- [ ] Symbols, pin mappings and footprints are checked against package drawings.
- [ ] Stackup and fabrication rules are confirmed with the manufacturer.
- [ ] Critical placement, routing and return-current paths are reviewed.
- [ ] Power, thermal, EMC, RF and safety constraints are addressed where applicable.
- [ ] ERC/DRC findings are resolved or justified.
- [ ] Fabrication and assembly outputs are independently inspected.
- [ ] Bring-up steps, test points and acceptance criteria are documented.
- [ ] No unperformed simulation, fabrication or test is claimed as completed.
