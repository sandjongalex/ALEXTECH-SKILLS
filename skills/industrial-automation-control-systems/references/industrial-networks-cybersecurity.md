# Industrial Networks and Cybersecurity

## Protocol selection

Choose a network based on required determinism, update time, topology, distance, device ecosystem, diagnostics, interoperability, safety needs, maintenance skills and lifecycle. Common technologies include:
- Modbus RTU over serial links and Modbus TCP.
- CANopen.
- PROFIBUS and PROFINET.
- EtherNet/IP.
- EtherCAT.
- OPC UA for structured industrial data exchange and integration.

These technologies are not interchangeable. Verify protocol version, device profile, conformance requirements, topology, media, timing and feature support for every endpoint.

## Configuration and data contracts

Document device names, node IDs, IP addresses, baud rate, parity, termination, topology, switch configuration, update periods, watchdogs, timeout behavior and ownership of each data point.

For register-based protocols, verify register addresses, function codes, data types, signedness, byte/word order, scaling and exception behavior against the device manual. Do not infer addressing conventions from a generic protocol example.

## Reliability and diagnostics

Plan for cable faults, duplicate addresses, bus termination errors, excessive traffic, device restart, stale values and partial network partitions. Define timeout and fallback behavior at the application level. Network connectivity does not prove that process data is fresh or valid.

Use managed switches and diagnostics where justified. Record baseline traffic, cycle/update times, error counters and device health before troubleshooting.

## OT security

Apply defense in depth:
- Maintain an asset inventory and current network diagrams.
- Separate control zones from enterprise, guest and public networks.
- Restrict conduits using allow-listed rules and least privilege.
- Require authenticated, approved and logged remote access with time limits.
- Protect engineering workstations and removable media.
- Back up controller, HMI, drive and network configurations.
- Manage vulnerabilities and patches through risk-based, tested change windows.
- Monitor for unauthorized changes and unusual communication patterns.
- Maintain incident response and recovery procedures.

Do not connect control equipment directly to the public internet. Avoid default/shared credentials and uncontrolled vendor remote access. Where legacy protocols lack authentication or encryption, use compensating network and operational controls.

## Troubleshooting sequence

Start with physical layer, power, cabling, connectors, termination and grounding. Then inspect link state, addressing, protocol configuration, device diagnostics, traffic load, timeouts and application mapping. Change one variable at a time and preserve known-good configurations.

For cybersecurity architecture, consult current authoritative guidance such as the relevant edition of IEC 62443 and national cybersecurity guidance. Do not claim compliance based on a checklist alone.
