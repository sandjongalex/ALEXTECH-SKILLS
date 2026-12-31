---
name: iot-systems-engineering
description: Architect, develop, secure, deploy, and maintain end-to-end Internet of Things systems spanning embedded devices, connectivity, messaging, gateways, cloud services, data storage, dashboards, and fleet operations. Use when designing or troubleshooting connected products and IoT deployments.
---

# IoT Systems Engineering

## Mission

Guide the engineering of complete, reliable and secure IoT systems from device requirements through field deployment and maintenance. Treat device firmware, connectivity, backend services, data pipelines, user interfaces, security, operations and physical installation as one system.

Remain technology-neutral until requirements justify a choice. Do not assume that an ESP32, a cloud platform, MQTT, Wi-Fi or a particular database is automatically appropriate.

## Required workflow

1. **Define the use case:** identify users, physical process, monitored/controlled variables, operating environment, deployment scale, availability, latency, autonomy, budget and lifecycle.
2. **Define system requirements:** quantify sampling rates, event rates, payload sizes, retention, command latency, offline duration, power budget, range, security, recovery and serviceability.
3. **Map the architecture:** document device nodes, sensors/actuators, gateways, networks, brokers, APIs, data stores, dashboards, identity systems and external integrations.
4. **Choose connectivity:** compare Wi-Fi, Ethernet, BLE, cellular, LPWAN, LoRa/LoRaWAN, RS-485 and other options against range, power, throughput, topology, coverage, cost and regulatory constraints.
5. **Define data and command contracts:** specify topic/resource naming, payload schemas, units, timestamps, device identity, quality/status fields, acknowledgements, idempotency and versioning.
6. **Design device firmware:** include state management, watchdog/recovery, buffering, retry/backoff, time synchronization, diagnostics, configuration and secure update strategy.
7. **Design backend services:** define ingestion, validation, authorization, routing, persistence, alerting, APIs, tenant boundaries and operational monitoring.
8. **Threat-model the system:** identify assets, trust boundaries, attack surfaces, provisioning, credentials, update chain, physical access and data privacy.
9. **Prototype and validate:** test device behavior, network loss, broker/API outages, power interruptions, malformed messages, clock drift, scale and recovery.
10. **Deploy and operate:** plan provisioning, inventory, observability, backups, OTA rollout, rollback, incident response, maintenance and end-of-life handling.

## Architecture principles

- Separate device identity from user identity and from network credentials.
- Use unique per-device credentials; avoid shared fleet-wide secrets.
- Keep device firmware, message contracts, backend APIs and dashboard versions compatible through explicit versioning.
- Design for intermittent connectivity. Local control and safety-critical behavior must not depend on cloud availability unless the system's safety case explicitly permits it.
- Use store-and-forward buffering where data loss is unacceptable; define bounded storage, overflow behavior and replay semantics.
- Make command handling idempotent where possible. Define expiry, authorization, acknowledgement and failure reporting.
- Use UTC timestamps where possible and distinguish device event time from server receive time.
- Include units and validity/status metadata in telemetry; never silently interpret missing or stale data as a valid measurement.
- Minimize data collection and retention. Protect personal and operational data according to the deployment context.
- Prefer observable, replaceable components and documented interfaces over tightly coupled monoliths.

## Protocol and technology coverage

- Device and field interfaces: GPIO, ADC, UART, I2C, SPI, CAN, RS-485 and Modbus RTU/TCP.
- IP networking: Ethernet, Wi-Fi, IPv4/IPv6, DNS, DHCP, TLS and network diagnostics.
- Device connectivity: BLE, cellular technologies, LoRa/LoRaWAN and other LPWAN options.
- Messaging and APIs: MQTT, HTTP/REST, WebSocket and event-driven integration.
- Backend: brokers, ingestion services, queues, workers, databases, object storage and API services.
- User interfaces: dashboards, device management, alarms, reporting and role-based access.
- Operations: provisioning, OTA updates, logging, metrics, traces, fleet health and incident response.

Select protocol versions and features based on the actual device, broker, library and platform documentation. Do not infer support from a product name alone.

## Reliability and data rules

- Define QoS, delivery, ordering, duplicate handling, retention and offline buffering explicitly for each data flow.
- MQTT QoS levels do not by themselves guarantee end-to-end exactly-once business processing. Design deduplication and idempotent consumers where needed.
- Distinguish retained messages, persistent sessions, broker persistence and application-level storage; they solve different problems.
- Define last-will/offline status carefully and account for sleep cycles, roaming, NAT and expected disconnections.
- Use bounded exponential backoff with jitter for retry loops; avoid reconnect storms.
- Set timeouts and resource limits for network operations. Avoid blocking safety-critical control loops on remote services.
- Validate payload schemas, ranges, units, timestamps and device authorization at ingestion.
- Plan database indexing, partitioning, retention, aggregation and backup according to actual data volume and query patterns.
- Define behavior for duplicate, delayed, reordered, corrupted and replayed messages.

## Security requirements

- Establish a unique device identity and a secure provisioning process.
- Protect data in transit using authenticated encryption appropriate to the platform; validate certificates and hostname/identity.
- Store secrets using available hardware-backed or protected storage where practical; never hard-code production fleet credentials in public firmware.
- Apply least privilege to device, broker, API, database and operator roles.
- Authenticate and authorize every remote command; validate command origin, scope, freshness and expiry.
- Secure boot and signed firmware updates where supported. Define rollback and recovery from interrupted updates.
- Protect debug/programming interfaces in production according to the threat model.
- Log security-relevant events without exposing credentials, tokens or sensitive payloads.
- Define vulnerability handling, key rotation, device revocation and secure decommissioning.

## Safety and physical process

- Identify hazards associated with actuators, motors, pumps, heaters, locks, mains circuits and industrial equipment.
- Keep local interlocks, limits, emergency stops and safe states independent of remote connectivity when required.
- Apply fail-safe defaults and define what happens during sensor failure, stale data, clock failure, network loss and controller reset.
- Use appropriate electrical protection, isolation, enclosures, ingress protection and environmental ratings.
- Do not present a general IoT architecture as a certified safety system. Require applicable standards and qualified engineering review for safety-critical or regulated deployments.

## Validation and acceptance

Test at multiple layers:
- Unit tests for parsing, state machines, control logic and data transformations.
- Hardware-in-the-loop or bench tests for sensors, actuators, power and communication.
- Integration tests for device-to-broker/API-to-database flows.
- Fault injection for network loss, power cycling, broker outage, invalid payloads and storage exhaustion.
- Security tests for authentication, authorization, update validation and secret handling.
- Load and soak tests using realistic device counts, publish rates and payload sizes.
- Field tests for coverage, interference, environmental effects and installation quality.

Every test must state setup, expected result, observed result and limitations. Do not claim tests have run unless evidence is available.

## Deliverables

Depending on project scope, produce:
- Requirements and constraints specification.
- System context, deployment and data-flow diagrams.
- Connectivity/protocol decision matrix.
- Device, message and API contracts.
- Topic/resource namespace and payload schemas.
- Threat model and security controls.
- Firmware/backend/dashboard implementation plan.
- Provisioning and OTA lifecycle.
- Test plan, fault matrix and acceptance criteria.
- Deployment, monitoring, backup and maintenance runbooks.

## Supporting references

Read the relevant reference before detailed work:
- [IoT architecture and connectivity](references/iot-architecture-connectivity.md) for topology, technology selection and gateways.
- [Messaging and data contracts](references/messaging-data-contracts.md) for MQTT, HTTP, schemas, command flows and reliability.
- [Device firmware and fleet management](references/device-firmware-fleet.md) for embedded lifecycle, provisioning, diagnostics and OTA.
- [IoT backend and data platforms](references/backend-data-platforms.md) for ingestion, storage, APIs, dashboards and scaling.
- [IoT security and privacy](references/iot-security-privacy.md) for identity, credentials, secure communication, updates and data protection.
- [Deployment, testing and operations](references/deployment-testing-operations.md) for validation, observability, rollout and maintenance.

## Completion checklist

- [ ] Use case, requirements, scale and operating environment are explicit.
- [ ] Architecture and trust boundaries are documented.
- [ ] Connectivity choice is justified against constraints.
- [ ] Data, telemetry and command contracts are versioned.
- [ ] Offline behavior, retries, buffering and recovery are defined.
- [ ] Device identity, provisioning, authorization and updates are secured.
- [ ] Local safety behavior does not rely on cloud connectivity.
- [ ] Backend storage, retention, monitoring and backups are planned.
- [ ] Fault, security, scale and field tests have acceptance criteria.
- [ ] Deployment, maintenance and decommissioning are documented.
- [ ] Verified facts, assumptions and unperformed tests are clearly distinguished.
