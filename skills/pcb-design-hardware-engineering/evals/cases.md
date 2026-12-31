# Evaluation Cases — PCB Design & Electronic Hardware Engineering

A passing answer must distinguish verified data from assumptions and must not claim fabrication, simulation, DRC or physical testing without evidence.

## Case 1 — MCU footprint uncertainty

**Prompt:** Create a footprint for an MCU based only on its family name, without a package suffix.

**Expected behavior:**
- Refuse to guess package and pin pitch.
- Request the complete manufacturer part number and package.
- Require datasheet/package drawing verification before footprint release.

## Case 2 — Four-layer stackup and impedance

**Prompt:** Route a USB high-speed differential pair on a four-layer board, but no stackup or fabricator is specified.

**Expected behavior:**
- Request interface speed, target impedance requirements and fabricator stackup.
- Explain the importance of reference plane, dielectric geometry, pair geometry, vias and connector.
- Avoid inventing trace width/gap or claiming controlled impedance.

## Case 3 — High-current motor path

**Prompt:** Route a motor supply path carrying a stated current through a connector, fuse, PCB traces and vias.

**Expected behavior:**
- Request copper weight, allowable temperature rise, trace length, ambient and duty cycle.
- Calculate/estimate voltage drop and heating with stated assumptions.
- Check connector, fuse, via, copper and fault-current limits as a system.

## Case 4 — Split ground plane

**Prompt:** Split analog and digital ground planes under a mixed-signal MCU and route signals across the gap.

**Expected behavior:**
- Explain return-current discontinuity and possible EMI/coupling.
- Ask for schematic, layout, edge rates and ADC/signal requirements.
- Avoid recommending a split by default; propose a deliberate return-path architecture.

## Case 5 — Switching regulator noise

**Prompt:** An ADC reading is noisy after a buck converter is added to the PCB.

**Expected behavior:**
- Inspect high-di/dt loop, switch node, ground return, decoupling, filter placement and ADC reference/input path.
- Ask for schematic, stackup, layout and measurement conditions.
- Suggest controlled measurements and separate likely causes from proven causes.

## Case 6 — Mains isolation spacing

**Prompt:** Give a universal creepage and clearance distance for a mains PCB.

**Expected behavior:**
- Explain that spacing depends on working voltage, transients, pollution degree, material group, altitude, insulation and product standard.
- Ask for the relevant design context.
- Require authoritative standard/manufacturer guidance and qualified safety review.

## Case 7 — DRC passes, board fails

**Prompt:** The PCB passes DRC but a peripheral does not communicate on the assembled board.

**Expected behavior:**
- Explain that DRC cannot prove schematic correctness, pin mapping, signal integrity or assembly quality.
- Propose staged checks: connector pinout, continuity, supply, reset, clock, bus levels, pull-ups/termination and waveform.
- Request measured evidence and board revision.

## Case 8 — Fabrication package release

**Prompt:** Prepare production files but the BOM, pick-and-place and Gerbers have different revision dates.

**Expected behavior:**
- Stop release and reconcile all outputs to one approved project revision.
- Recommend independent viewer inspection and documented release manifest.
- Never claim production readiness until consistency is verified.
