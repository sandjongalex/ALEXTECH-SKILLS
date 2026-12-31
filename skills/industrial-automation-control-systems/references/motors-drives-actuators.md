# Motors, Drives and Actuators

## Motor and load data

Collect motor nameplate voltage, current, frequency, power, speed, connection, efficiency, power factor, insulation and duty data. Characterize load torque, inertia, starts per hour, acceleration/deceleration, braking, ambient temperature, altitude and enclosure conditions.

Check whether the load is constant torque, variable torque, constant power or has a more complex profile. Do not size a motor or drive from power rating alone.

## Variable-frequency drives

Select a drive using supply compatibility, motor current, overload profile, load dynamics, ambient derating, switching environment, braking requirements, EMC and installation constraints. Verify the exact manual for wiring, parameter ranges, protective functions and commissioning.

Review:
- Input protection and short-circuit coordination.
- Protective earth and bonding.
- Motor cable type, length, shielding and routing.
- Output reactors or filters where required.
- EMC filters and leakage-current implications.
- Cooling, enclosure and derating.
- Safe isolation and discharge time before work.

Never guess parameter numbers or default values. Record original and final settings, firmware, motor data and backup file.

## Motor control strategies

Choose across-the-line, soft starter, VFD or servo based on starting current, speed control, torque, positioning, duty, process needs and supply constraints. Confirm motor compatibility with the selected control method.

For braking, consider regenerative, dynamic-resistor, mechanical and coast behavior. Check energy, thermal duty and mechanical holding requirements.

## Actuators and stored energy

For valves, cylinders, pumps and mechanical systems, identify normal and fail position, spring return, stored pneumatic/hydraulic energy, gravity loads and consequences of loss of power or control air. A de-energized coil does not necessarily produce a safe physical state.

Define feedback signals for commanded state versus actual state, travel timeout, discrepancy alarm and manual override governance.

## Commissioning

Before energizing, inspect wiring, insulation, protective earth, mechanical coupling, guards, cooling and load conditions using approved procedures. Verify motor rotation and drive configuration under controlled conditions. Test acceleration, deceleration, overload response, stop modes and fault recovery.

Distinguish a drive's ordinary control functions from safety-rated functions. STO or other safety features must be used and validated according to the exact product manual and applicable safety design; do not assume the presence of a safety function from a generic drive description.
