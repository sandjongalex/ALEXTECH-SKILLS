# PCB Manufacturing, Assembly and Verification

## 1. Confirm fabrication capability

Before finalizing design rules, obtain the chosen manufacturer's current capabilities for:
- Minimum track/space and copper weights.
- Finished hole sizes, drill tolerances and via aspect ratio.
- Board thickness, material and impedance control.
- Solder-mask registration and minimum dam.
- Edge plating, slots, castellations and surface finish.
- Panelization, tooling and outline tolerances.

Manufacturer capability varies by process, material, order and revision. Do not rely on generic online limits as a production guarantee.

## 2. DFM and DFA

Review the board for:
- Annular ring, solder-mask and copper-to-edge clearances.
- Drill-to-copper spacing, slots and unsupported holes.
- Component spacing, courtyard overlap and polarity marking.
- Assembly orientation, fiducials, tooling holes and panel rails.
- Solder-paste apertures, thermal pads and fine-pitch packages.
- Rework access, test access and connector accessibility.

Ask the assembler about preferred fiducials, panelization, paste reduction and special process constraints.

## 3. Release package

Typical fabrication outputs include Gerbers or another agreed format, NC drill files, board outline, stackup and fabrication notes. Assembly outputs may include BOM, centroid/pick-and-place, assembly drawings, polarity/orientation notes and special instructions.

Confirm file format, units, origin, layer mapping, drill mapping and revision. Generate outputs from the released project state, not from an untracked intermediate copy.

## 4. Independent output inspection

Open the generated fabrication files in a viewer independent of the EDA editor where possible. Confirm:
- Correct board outline and dimensions.
- Copper layers, solder mask, silkscreen and paste.
- Drill locations and plated/non-plated distinction.
- Layer order, mirrored text and polarity marks.
- No missing copper, unintended shorts or disconnected islands.

Compare the outputs with the approved PCB revision.

## 5. Bring-up

Prepare a staged test plan:
1. Visual inspection and unpowered resistance checks.
2. Verify polarity and supply-to-ground resistance.
3. Power from a current-limited source where appropriate.
4. Check rails and current consumption before inserting sensitive modules.
5. Verify clocks, reset, programming and communication.
6. Test analog, digital, RF and power functions independently.
7. Run load, thermal and fault tests within safe limits.

Record board revision, assembly lot, firmware version, test setup, measured values, failures and rework.

## 6. Revision control

Use a clear revision identifier on the PCB and in all release files. Record engineering changes, component substitutions, footprint edits and manufacturing deviations. Never mix BOM, pick-and-place and Gerber files from different revisions.
