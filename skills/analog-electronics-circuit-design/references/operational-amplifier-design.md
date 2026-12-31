# Operational Amplifier Design

## 1. Start with the real device

An op-amp is not an ideal amplifier. From the exact datasheet, verify:
- Supply voltage range and single/dual-supply operation.
- Input common-mode range over supply and temperature.
- Output voltage swing versus load.
- Input offset voltage, bias current and input noise.
- Gain-bandwidth product and open-loop gain.
- Slew rate and settling behavior.
- Output current, capacitive-load behavior and stability.
- Input/output phase reversal and shutdown behavior, if relevant.

## 2. Common configurations

For an ideal inverting amplifier, (A_v=-R_f/R_{in}). For an ideal non-inverting amplifier, (A_v=1+R_f/R_g). These equations assume linear closed-loop operation and suitable feedback.

A voltage follower has nominal gain one but still needs a stable device with adequate input/output range and load drive.

For summing, differential and instrumentation stages, derive the transfer equation from the actual resistor network and check resistor matching and common-mode constraints.

## 3. Headroom and bandwidth

Calculate the maximum input and output signals over the full frequency range. Check output swing under the actual load, not only unloaded typical values.

A first-order bandwidth estimate from closed-loop gain and GBW is only an approximation. Slew-rate limiting is separate: for a sine wave, the minimum slew rate is (SR ge 2pi f V_{pk}). Add design margin and verify distortion/settling requirements.

## 4. Stability

Feedback layout, capacitive loads, bypassing and source impedance can affect stability. Follow the manufacturer's compensation and layout recommendations. Do not assume every op-amp is unity-gain stable.

Place local supply bypass capacitors close to the device pins, following the datasheet and board layout guidance. Consider return-current paths and avoid long high-impedance input traces.

## 5. Comparator use

An op-amp is not automatically a suitable comparator. Check overdrive recovery, input range, output structure and speed. Prefer a comparator when fast switching, defined logic levels, hysteresis or open-collector/open-drain behavior is required.

## 6. Validation

Measure input common-mode voltage, output swing, closed-loop gain, frequency response, slew behavior and load response. Record supply, load, probe, temperature and waveform conditions.
