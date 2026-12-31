# Robotics Kinematics and Dynamics

## Coordinate frames

Define frames for world/map, odometry, robot base, joints, tools and sensors. State handedness, axis directions, units and transform convention. Use homogeneous transforms or another explicit representation consistently. Verify transform composition order and parent/child relationships.

For rotations, distinguish Euler angles, rotation matrices and quaternions. Be explicit about angle units, rotation order, quaternion component order and normalization. Avoid comparing orientation values without accounting for equivalent representations.

## Mobile robot kinematics

For a differential-drive robot with wheel radius r, track width b, and wheel angular velocities ωR and ωL:

- Linear velocity: v = r(ωR + ωL)/2
- Angular velocity: Ω = r(ωR - ωL)/b

These ideal equations assume the stated wheel convention and no significant slip. Confirm sign, wheel assignment, effective radius and track width experimentally.

For other drive types, derive the model from actual geometry and wheel arrangement. Do not reuse differential-drive equations for Ackermann or omnidirectional platforms.

## Manipulator kinematics

Define joint variables, link dimensions, joint limits and frame convention. Use forward kinematics to map joint state to end-effector pose. Inverse kinematics may have multiple solutions, no solution, or singular configurations.

Check:
- Reachability and joint-limit compliance.
- Singularities and conditioning.
- Collision and self-collision.
- Payload and torque constraints.
- Tool-center-point calibration.

Do not invent Denavit–Hartenberg parameters or link geometry. Confirm the convention and dimensions from the actual model.

## Dynamics and sizing

Estimate translational force, rotational torque, inertia, friction, gravity and external loads. For a wheel-driven mobile platform, account for robot mass, acceleration, slope, rolling resistance, wheel radius, gear ratio, efficiency and traction.

For a motor/gearbox, distinguish motor-shaft torque from output torque, continuous rating from peak rating, and electrical input power from mechanical output power. Check thermal duty and driver current limits.

Include uncertainty and margins; verify the result against manufacturer curves and physical measurements. A simplified calculation is a sizing estimate, not a validated dynamic model.
