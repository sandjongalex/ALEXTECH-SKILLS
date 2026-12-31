# IoT Messaging and Data Contracts

## 1. Define messages before implementation

For every message type, specify:
- Purpose and direction.
- Device identity and authorization scope.
- Schema and schema version.
- Timestamp semantics and timezone.
- Units, precision, valid ranges and quality/status flags.
- Delivery expectation, expiry and duplicate behavior.
- Maximum payload size and rate limits.

Prefer explicit, documented schemas such as JSON or a compact binary format selected for the device constraints. Validate at both producer and consumer boundaries.

## 2. MQTT design

Define broker address, transport security, client identity, topic namespace, QoS, retain behavior, session behavior, keepalive, expiry, will message, payload limits and authorization rules.

A possible topic pattern is:
`v1/{tenant}/{site}/{device_id}/telemetry/{metric}`
This is only an example; avoid putting secrets or personal information in topic names.

- QoS 0: at-most-once delivery; messages may be lost.
- QoS 1: at-least-once delivery; duplicates are possible.
- QoS 2: protocol-level exactly-once delivery between MQTT peers, but not an end-to-end guarantee for business processing, database writes or external side effects.

Retained messages are useful for selected latest-state values, not a replacement for event history. Define whether a retained value can become stale and how consumers detect that.

## 3. Commands and acknowledgements

Use separate command and acknowledgement flows. Include a unique command ID, issuer, target, requested action, issue time, expiry, correlation ID and schema version.

The device should validate authorization, command freshness and allowed state before execution. Return accepted/rejected, executing, succeeded/failed states where useful. Make retries safe through idempotency or explicit duplicate detection.

Never expose an unauthenticated topic or endpoint that can trigger a physical action.

## 4. HTTP and WebSocket APIs

Define resource paths, methods, authentication, authorization, validation, pagination, rate limits, error codes and versioning. Use TLS and avoid placing credentials in URLs.

WebSocket connections require authentication, authorization per message, heartbeat handling, reconnect strategy and bounded queues.

## 5. Reliability

Plan for duplicate, delayed, reordered and missing messages. Use sequence numbers or event identifiers where ordering and deduplication matter. Distinguish event time from ingestion time.

For intermittent devices, specify offline queue size, persistence, expiry, replay order and behavior when storage fills. Use bounded retries with exponential backoff and jitter.

## 6. Payload example

```json
{
  "schema_version": 1,
  "device_id": "device-001",
  "event_id": "unique-event-id",
  "event_time": "2026-12-31T12:00:00Z",
  "metric": "temperature",
  "value": 24.7,
  "unit": "degC",
  "quality": "valid"
}
```

This is illustrative only. Define identifiers, schema validation, authentication context, precision and allowable ranges for the actual deployment.
