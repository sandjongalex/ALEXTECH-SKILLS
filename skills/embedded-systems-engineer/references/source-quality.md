# Technical source quality

## Preferred source order

1. Exact component datasheet and errata from the manufacturer.
2. Official reference manual and official hardware design guidelines.
3. Official SDK/framework documentation and release notes.
4. Official protocol specification or standards body publication.
5. Manufacturer application notes and evaluation-board schematics.
6. Reputable technical books, peer-reviewed papers, and established engineering references.
7. Community forums and blogs as leads—not as sole authority for safety-critical or device-specific facts.

## Verify document identity

Record the manufacturer, complete part number, document number, revision, publication date, and relevant page/section when available. Confirm that a module breakout board has not added level shifters, regulators, pull-ups, protection, or other circuitry that changes the bare-chip behavior.

## Claims that require evidence

Seek primary-source evidence for:

- Absolute maximum and recommended operating conditions.
- Input thresholds and pin tolerance.
- Current limits and power dissipation.
- Pin multiplexing and alternate functions.
- Clock, ADC, timer, DMA, and peripheral capabilities.
- Register addresses, bit definitions, reset values, and side effects.
- Communication timing, frame formats, CRC/checksum, and electrical layers.
- Flash endurance, retention, and boot behavior.

## Citation discipline

Attach a source to each critical numeric or device-specific claim. If the source cannot be checked, mark the claim **To verify** and avoid presenting it as a fact. Do not cite a generic family document when the exact device has a different datasheet or errata.
