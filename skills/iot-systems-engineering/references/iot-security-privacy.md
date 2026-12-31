# IoT Security and Privacy

## 1. Threat model

Identify assets, actors, trust boundaries, attack surfaces and consequences. Consider device theft, debug-port access, malicious firmware, credential leakage, rogue gateways, broker abuse, API authorization flaws, replay, denial of service and supply-chain compromise.

## 2. Identity and provisioning

Use unique device identities and per-device credentials. Define enrollment, authentication, authorization, rotation, revocation and recovery. Do not ship production devices with shared default credentials.

## 3. Secure communication

Use authenticated encrypted transport where supported. Validate certificate chains and peer identity; do not disable certificate verification to bypass connection errors. Define certificate renewal and time synchronization dependencies.

## 4. Authorization

Apply least privilege separately to devices, gateways, services, users and operators. A device should publish and subscribe only to resources required for its function. Remote actuator commands require explicit authorization and validation.

## 5. Firmware and supply chain

Verify signed firmware or authenticated update packages. Protect build and signing infrastructure. Track firmware dependencies, bootloader versions and hardware compatibility. Define vulnerability response and update support lifetime.

## 6. Data protection

Collect only necessary data. Classify sensitive telemetry and personal data, define access and retention, protect backups, and provide deletion/export procedures where required by law or contract.

Avoid logging passwords, tokens, private keys or unnecessary personal information. Restrict production data access and audit privileged operations.

## 7. Resilience and incident response

Define rate limits, abuse detection, credential revocation, device quarantine, recovery and incident communication. Security controls should not create unsafe physical behavior; define local safe states for loss of trust or connectivity.

## 8. Review

Use recognized security guidance and applicable law/standards for the product and jurisdiction. This reference is an engineering checklist, not a certification or legal opinion.
