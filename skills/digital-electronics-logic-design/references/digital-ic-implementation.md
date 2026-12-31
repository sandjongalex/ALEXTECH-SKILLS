# Digital IC Implementation Reference

## Logic families

TTL and CMOS families may use different supply ranges, input thresholds, output drive and power characteristics. Do not assume a nominal 5 V logic output is compatible with every 3.3 V input, or that a 3.3 V output is recognized as HIGH by every 5 V input.

Check exact datasheet values:
- Recommended supply range.
- VIH and VIL input thresholds.
- VOH and VOL output levels at stated load.
- Absolute maximum input voltage.
- Input leakage and output current.
- Propagation delay and switching frequency.
- Power dissipation and temperature range.

## Wiring and layout

- Place decoupling capacitors close to IC supply pins as specified by the datasheet.
- Do not leave CMOS inputs floating.
- Keep clock and fast edges away from sensitive analog signals where practical.
- Use suitable pull-ups for open-drain/open-collector outputs.
- Check fan-out by current and capacitance, not only by gate count.
- Consider reset startup behavior and power sequencing.

## Bench validation

Use a truth-table test for combinational logic and a clocked sequence test for sequential logic. Record supply, inputs, outputs, clock, reset and expected/observed states. Use instruments with suitable voltage and bandwidth ratings.
