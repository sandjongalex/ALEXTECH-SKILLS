# Actuation and Motion Control

## Actuator selection

Collect motor type, rated voltage/current, torque-speed curve, continuous and peak limits, thermal behavior, encoder, gearbox, backlash, efficiency, duty cycle and environmental constraints. Check driver voltage/current, regenerative behavior, cooling and fault reporting.

Choose gearing from required output speed, torque, resolution and mechanical constraints. Consider reflected inertia, backlash, compliance, friction and drivetrain efficiency.

## Feedback and odometry

Verify encoder counts per revolution, quadrature multiplication, gear ratio, wheel radius and direction. Distinguish counts at the motor shaft from counts at the output shaft. Calibrate effective wheel radius and track width; wheel slip and floor irregularity cause odometry drift.

Use independent measurements where possible to characterize drift and bias. Do not treat integrated wheel odometry as globally accurate without correction.

## Control loops

Define sample period, sensor latency, actuator update rate, saturation and operating envelope. A PID controller requires correct sign, scaling and feedback direction. Include anti-windup, output limits, derivative filtering and safe behavior on invalid feedback.

Consider feedforward for known dynamics and trajectory tracking when appropriate. Select control architecture based on plant model, compute constraints and performance requirements rather than assuming one controller is universally best.

## Trajectory and stopping

Specify velocity, acceleration, jerk, curvature and joint limits. Account for payload, slope, traction, braking, actuator limits and control latency. Test stopping behavior at worst credible speed and load in a controlled area.

Distinguish a commanded stop, controlled deceleration, motor disable and safety-rated stop. The physical result depends on mechanics, brakes, gravity and stored energy.

## Fault detection

Monitor command-versus-feedback discrepancy, overcurrent, thermal warning, overspeed, stall, encoder failure, undervoltage and driver faults. Define detection thresholds and time windows from system behavior and hardware limits. Test faults without exposing people or equipment to uncontrolled motion.
