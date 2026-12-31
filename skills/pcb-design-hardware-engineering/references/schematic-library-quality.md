# Schematic Capture and Component Library Quality

## 1. Schematic structure

Organize the design into functional blocks with clear signal flow. Use meaningful net names, explicit connector pin names, power symbols and hierarchical sheets where they improve readability.

Document:
- Supply inputs, voltage domains and current expectations.
- External interfaces and connector pinouts.
- Reset, boot, programming and debug signals.
- Protection, filtering, termination and pull-up/pull-down networks.
- Analog/digital boundaries and isolation barriers.
- Test points and required measurement access.

## 2. Symbol and pin mapping

Verify the symbol against the manufacturer's pin table. Pay attention to alternate-function pins, exposed pads, thermal pads, NC pins, power pins and pins with special startup requirements.

A visually plausible symbol is not proof of correct pin mapping. Cross-check the symbol, datasheet and package drawing.

## 3. Footprint verification

Check the recommended land pattern or package drawing for:
- Pad count, pitch, dimensions and numbering.
- Pin-1 marker and polarity.
- Exposed pad dimensions and via recommendations.
- Courtyard and component body outline.
- Solder-mask expansion and paste apertures.
- Assembly clearance and rework access.

For connectors and mechanical parts, verify mating orientation, insertion direction, mounting holes and keepout zones.

## 4. Electrical rule checking

Run ERC after schematic capture and after major edits. Investigate unconnected pins, conflicting drivers, power input warnings and accidental net splits. Do not silence warnings globally. Record the reason for every intentional exception.

## 5. Library governance

Use source-controlled libraries where possible. Record manufacturer part number, datasheet URL/revision, footprint source, verification date and any local modifications. Prefer manufacturer-provided data but still review it before production use.
