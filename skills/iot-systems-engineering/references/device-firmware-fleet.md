# IoT Device Firmware and Fleet Management

## 1. Device lifecycle

Plan manufacturing identity, provisioning, commissioning, normal operation, maintenance, ownership transfer, revocation and decommissioning.

Each device should have a stable unique identity. Store hardware revision, firmware version, configuration version and relevant capability metadata for diagnostics and compatibility.

## 2. Firmware architecture

Separate hardware drivers, sensor acquisition, control logic, connectivity, message serialization, persistence and diagnostics. Keep safety-critical local control independent from network tasks.

Use explicit state machines for startup, connected, offline, provisioning, update and fault states. Define watchdog use, reset causes, brownout handling and safe recovery.

## 3. Sensor and actuator handling

For each sensor, document range, accuracy, calibration, sampling interval, filtering, fault detection and stale-data behavior. For actuators, define permitted operating envelope, interlocks, command validation, feedback and safe state.

Never interpret a missing or stale sensor value as a healthy zero without an explicit domain rule.

## 4. Power and connectivity

Measure average, peak and sleep current in realistic operating modes. Include radio transmit bursts, sensor warm-up, regulator efficiency, battery aging and temperature. For battery devices, define low-battery thresholds and graceful shutdown behavior.

Avoid blocking control loops during DNS, TLS, broker connection or OTA operations. Use bounded timeouts and a queue/event architecture appropriate to the MCU.

## 5. Provisioning and credentials

Define a secure method to inject or derive per-device credentials. Protect manufacturing secrets and avoid shared default passwords. Provide a recovery and ownership-transfer procedure that does not expose fleet credentials.

## 6. OTA updates

Use authenticated update metadata and signed firmware where supported. Verify image integrity and compatibility before installation. Define staged rollout, power-loss recovery, rollback, version policy and failure reporting.

Do not update every device simultaneously by default. Use canary groups and monitor failure rates before expanding deployment.

## 7. Fleet observability

Expose useful health information such as firmware version, uptime, reset reason, signal quality, last contact, battery/supply status, queue depth, sensor faults and update status. Avoid sending high-volume diagnostics continuously when bandwidth or energy is constrained.

## 8. Decommissioning

Revoke credentials, remove device authorization, erase sensitive data where feasible, and update inventory. Ensure retired devices cannot reconnect with active credentials.
