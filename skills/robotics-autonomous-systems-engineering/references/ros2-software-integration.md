# ROS 2 Software Integration

## Version and environment discipline

Before giving executable instructions, identify ROS 2 distribution, operating system, installation method, language, middleware/RMW, package versions and target architecture. Use official documentation for the selected distribution. Commands and APIs can differ between releases.

Record dependency versions and build environment. Prefer reproducible workspaces and explicit package manifests. Do not assume a package supports every distribution or CPU architecture.

## Graph architecture

Use nodes to isolate responsibilities and define topics, services and actions according to interaction patterns:
- Topics for streams and asynchronous state.
- Services for bounded request/response operations.
- Actions for long-running goals that need feedback and cancellation.

Define message units, frame IDs, timestamps, quality fields, command validity and ownership. Avoid hidden dependencies on node startup order.

## QoS and communications

Choose QoS deliberately for reliability, durability, history/depth, deadline, lifespan and liveliness according to the data flow and endpoint capabilities. Ensure publisher/subscriber compatibility. A reliable setting does not by itself guarantee timely or semantically correct data.

Test packet loss, late joiners, queue depth, stale messages, CPU load and network interruption. Verify middleware behavior on the actual deployment network.

## Coordinate transforms

Maintain a documented TF tree with a clear parent-child structure and one authority for each transform. Validate transform availability, timestamps, frame naming and static/dynamic transform semantics. A syntactically valid transform tree can still be physically wrong.

## Lifecycle, launch and diagnostics

Use lifecycle management where it improves controlled startup/shutdown. Define readiness conditions and dependency handling. Launch files should expose important parameters and avoid embedding machine-specific assumptions.

Provide diagnostics for node health, sensor freshness, control status, resource use and communication quality. Log enough context to reproduce failures without exposing secrets or unnecessary personal data.

## Multi-robot and security considerations

Use namespaces, unique identities, network segmentation and explicit discovery configuration for multi-robot deployments. Protect remote access and restrict who can publish commands or change parameters. Do not assume ROS graph visibility is an authorization mechanism.

## Validation

Test nodes independently, then integration, timing, QoS, TF, launch/restart, bag replay and hardware interfaces. State whether results came from simulation, recorded data or physical robot tests. Never claim a build or runtime test without execution evidence.
