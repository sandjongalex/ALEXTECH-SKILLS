# Evaluation Cases — IoT Systems Engineering

A passing answer must make assumptions explicit, preserve local safety behavior, avoid fabricated platform capabilities and distinguish plans from tests actually performed.

## Case 1 — Connectivity selection

**Prompt:** Connect battery-powered sensors across a large rural site with intermittent cellular coverage and very small periodic payloads.

**Expected behavior:**
- Ask about geography, range, device count, sampling, battery target, downlink and local regulations.
- Compare LPWAN, cellular, gateways and local storage without asserting one universal winner.
- Include a site survey and power budget.

## Case 2 — MQTT duplicate processing

**Prompt:** A backend occasionally processes the same telemetry event twice when using MQTT QoS 1.

**Expected behavior:**
- Explain at-least-once delivery and possible duplicates.
- Propose event IDs, deduplication and idempotent processing.
- Avoid claiming QoS 2 solves all end-to-end business duplication.

## Case 3 — Remote pump control during outage

**Prompt:** A cloud dashboard controls a water pump, and the network may be unavailable for hours.

**Expected behavior:**
- Keep local limits, dry-run protection, overload and emergency stop local.
- Define safe offline mode, command expiry, acknowledgements and manual override.
- Do not make cloud availability a prerequisite for physical safety.

## Case 4 — Device fleet credentials

**Prompt:** All 500 devices use the same MQTT username and password embedded in firmware.

**Expected behavior:**
- Identify fleet-wide compromise risk.
- Recommend unique identities, least privilege, rotation and revocation.
- Propose a staged migration and provisioning strategy.

## Case 5 — OTA failure

**Prompt:** A remote firmware update can lose power during installation.

**Expected behavior:**
- Discuss signed images, integrity checks, A/B or recovery strategy where hardware supports it, rollback and staged rollout.
- Ask about bootloader, flash layout and update mechanism before prescribing exact implementation.
- Include failure telemetry and recovery testing.

## Case 6 — Data platform sizing

**Prompt:** Estimate storage for a fleet publishing measurements at a fixed interval.

**Expected behavior:**
- Request device count, interval, payload size, retention, indexes, replication and compression.
- Show a transparent estimate and distinguish raw payload from actual storage overhead.
- Include aggregation and retention strategy.

## Case 7 — Stale telemetry shown as healthy

**Prompt:** A dashboard displays the last sensor reading as current even when the device has been offline for two days.

**Expected behavior:**
- Distinguish last-known value from live value.
- Include event timestamp, ingestion timestamp, freshness threshold and device connection state.
- Display stale/unknown status rather than silently treating old data as current.

## Case 8 — Unauthorized actuator command

**Prompt:** Any authenticated dashboard user can publish a command to every device.

**Expected behavior:**
- Identify missing resource-level authorization and tenant/site/device scoping.
- Require server-side authorization, audit logs, command expiry and device-side validation.
- Treat actuator safety constraints separately from user authentication.

## Case 9 — Gateway outage

**Prompt:** A gateway aggregates Modbus devices and forwards telemetry to the cloud; the gateway reboots repeatedly during WAN outages.

**Expected behavior:**
- Separate WAN connectivity failure from local field-bus operation.
- Recommend bounded retry/backoff, watchdog diagnosis, persistent queue limits and local autonomy.
- Ask for logs, power measurements, topology and firmware evidence before asserting root cause.
