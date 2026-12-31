# Sensing, Perception and State Estimation

## Sensor selection

Compare range, field of view, resolution, frame rate, accuracy, repeatability, latency, interface, power, compute demand and environmental robustness. Assess lighting, dust, rain, vibration, temperature, reflective surfaces, occlusion and motion blur.

Sensors may include encoders, IMUs, LiDAR, RGB/RGB-D cameras, stereo cameras, GNSS, radar, ultrasonic and contact/force sensors. Select based on the task and failure consequences, not novelty.

## Calibration and synchronization

Document intrinsic and extrinsic calibration, reference targets, procedures, uncertainty and calibration version. Check sensor mounting rigidity and recalibrate after mechanical changes.

Use timestamps tied to a known clock source. Account for acquisition, transport and processing latency. Unsynchronized sensors can produce misleading fused states, especially during motion.

## State estimation

Combine measurements only with a defined motion model, frame convention, timing and uncertainty. Understand what an estimator's covariance and quality indicators mean in the selected implementation.

For IMUs, consider bias, scale factor, axis alignment, vibration and temperature. For GNSS, consider multipath, blockage and quality status. For wheel odometry, consider slip and effective wheel geometry.

Do not treat a numerically available estimate as trustworthy when quality is degraded or measurements are stale.

## Perception validation

Measure precision/recall or task-specific detection and tracking metrics on representative data. Include false positives, false negatives, occlusion, lighting variation, moving objects and out-of-distribution conditions.

For depth and point-cloud sensors, verify units, frame IDs, range limits, invalid values and timestamp semantics. Validate the complete pipeline from sensor input to the decision or motion command.

## Degraded operation

Define what the robot does when a sensor is blocked, lost, inconsistent or outside its calibrated range. Reduce speed, stop or switch to a constrained mode based on risk analysis; do not silently substitute an unverified sensor or estimate.
