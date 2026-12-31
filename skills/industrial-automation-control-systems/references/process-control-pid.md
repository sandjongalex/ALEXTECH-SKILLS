# Process Control and PID

## Define the control problem

Identify the process variable (PV), setpoint (SP), manipulated variable (MV), disturbances, sensor location, actuator, process range and operating modes. Establish whether the process is self-regulating or integrating and estimate dominant lag, dead time, nonlinearities and interactions.

Define the control objective: setpoint tracking, disturbance rejection, stability, product quality, energy use or constraint management. State acceptable overshoot, settling time, steady-state error and actuator movement.

## PID structure

A common idealized parallel form is:
`u(t) = Kp e(t) + Ki ∫e(t)dt + Kd de(t)/dt`
where error definition, sign convention, units and implementation vary. Many controllers use different parameterizations (gain/time, proportional band, integral time and derivative time). Translate parameters only after confirming the exact controller convention.

## Practical implementation

- Confirm direct or reverse action by tracing the physical effect of increasing output.
- Scale PV, SP and output consistently.
- Apply output limits and rate limits based on actuator and process constraints.
- Prevent integral windup during saturation, manual mode and actuator faults.
- Consider derivative on measurement to reduce setpoint kick, and filter derivative noise.
- Define sample/update time and verify it is appropriate for process dynamics.
- Implement bumpless manual/automatic transfer where required.
- Handle sensor bad quality, stale PV, actuator tracking and mode changes explicitly.

## Tuning

Choose a tuning method based on process type, risk, available data and operating constraints. Open-loop step tests and closed-loop methods require authorization and controlled conditions. Do not perform disruptive tests on a live process without process-owner approval and risk controls.

Start conservatively. Change one parameter set at a time, trend PV/SP/MV, record load and operating conditions, and check multiple operating points. Avoid relying on a single response or a tuning formula outside its assumptions.

## Advanced considerations

Cascade, feedforward, ratio, split-range, override and gain scheduling can improve performance but increase complexity. Define loop ownership, selector behavior, bumpless transfer and failure response. Check for interactions between coupled loops and actuator saturation.

## Evidence and records

Keep tuning date, controller mode, parameter convention, sample time, PV/SP/MV trends, process conditions, test method, observed response and rollback values. Clearly distinguish simulated behavior from field evidence.
