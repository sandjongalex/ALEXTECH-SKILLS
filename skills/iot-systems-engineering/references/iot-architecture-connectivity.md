# IoT Architecture and Connectivity

## 1. Start from requirements

Record deployment size, geography, indoor/outdoor conditions, power availability, data volume, latency, mobility, autonomy, installation constraints, service coverage and recurring costs.

Avoid selecting a radio technology based only on its advertised maximum range or data rate. Real performance depends on antennas, obstructions, interference, transmit power, duty cycle, regional rules, topology and installation.

## 2. Common architecture patterns

- **Direct-to-cloud device:** suitable when each device has IP connectivity and can securely reach backend services.
- **Gateway architecture:** field devices use a local bus or short-range radio; a gateway aggregates, translates, buffers and forwards data.
- **Edge-first architecture:** local processing and control continue during WAN/cloud outages; cloud services provide fleet-level monitoring and coordination.
- **Hybrid architecture:** local automation, cloud analytics and remote management coexist with clearly defined authority and fallback behavior.

Document trust boundaries, network zones, failure domains and ownership of each function.

## 3. Connectivity selection

| Technology | Typical strengths | Important constraints |
|---|---|---|
| Ethernet | Stable wired IP, throughput, power options | Cabling, installation and physical access |
| Wi-Fi | IP connectivity and broad device ecosystem | Coverage, interference and power consumption |
| BLE | Low-power short-range links and commissioning | Range, phone/gateway dependency and topology |
| Cellular | Wide-area coverage and mobility | Coverage, SIM/eSIM lifecycle, subscription and energy |
| LoRa/LoRaWAN | Long-range, low-data-rate telemetry | Payload, duty-cycle/regional limits, downlink and gateway coverage |
| RS-485/Modbus | Robust wired multidrop industrial links | Bus topology, termination, biasing and addressing |

Treat the table as a screening guide, not a substitute for a site survey or detailed protocol design.

## 4. Gateways and edge computing

Define whether the gateway performs protocol translation, local rules, buffering, device authentication, time synchronization, remote management or local user interface functions.

Specify what continues during WAN loss and what data is buffered. Secure the gateway as a high-value trust boundary: harden services, restrict inbound access, protect credentials and provide signed updates.

## 5. Network planning

Document addressing, DNS, DHCP/static allocation, firewall rules, outbound destinations, ports, certificates, proxy requirements and time synchronization. For constrained devices, define connection lifecycle and power cost.

For wireless deployments, perform representative site tests and record signal quality, packet loss, latency, retry rate and antenna placement. Avoid relying solely on theoretical coverage.
