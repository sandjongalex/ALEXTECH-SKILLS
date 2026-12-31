# HMI, SCADA and Functional Safety Boundaries

## HMI and SCADA purpose

HMI supports local operator interaction; SCADA may provide supervisory monitoring and control across equipment or sites. Define which system owns commands, modes, setpoints, alarms, trends, recipes and audit records.

Design screens around operator tasks:
- Clear process overview and navigation.
- Consistent status, units, ranges and equipment states.
- Distinguishable alarm, warning, inhibited and unavailable conditions.
- Trends with time context and data-quality indication.
- Role-appropriate commands and confirmation for consequential actions.
- Clear feedback for command accepted, executing, completed or rejected.

Avoid excessive animation, decorative clutter, alarm flooding and ambiguous colors. Provide text or symbols in addition to color.

## Alarm management

An alarm should indicate an abnormal condition requiring operator action. Define cause, consequence, priority, operator response, allowable response time, deadband, delay and shelving policy. Distinguish alarms from events, status messages and maintenance advisories.

Review nuisance, chattering, stale and standing alarms. Alarm rationalization should involve process and operations personnel and follow applicable site standards.

## Historian and time

Define sampling, deadband, compression, retention, timestamp source, time synchronization, data quality and behavior during network loss. Preserve event ordering and distinguish source timestamps from server receipt times where relevant.

## Functional safety boundary

Functional safety is a lifecycle, not a single PLC feature. It includes hazard analysis, safety requirements, architecture, certified equipment selection, implementation, verification, validation, operation, proof testing, modification control and decommissioning.

Relevant standards may include IEC 61508, IEC 61511, IEC 62061, ISO 13849 and IEC 60204-1, depending on the application and jurisdiction. Confirm scope and current editions from authoritative standards bodies or qualified specialists. Do not infer the required standard or target integrity/performance level from a brief description.

A standard HMI alarm, ordinary PLC rung, network command or software permissive is not a substitute for a required safety function. Do not provide instructions to bypass guards, emergency stops, interlocks or protective devices.

For safety-related work, request the approved risk assessment and safety requirements specification, and defer design/validation to competent, authorized personnel. Never claim certification or compliance without formal evidence.

## Operator and maintenance practices

Provide role-based access, event/audit logs, controlled setpoint limits, approved engineering access, backup and restore procedures, and clear handover documentation. Ensure operators understand degraded modes and what to do when SCADA, network or historian services are unavailable.
