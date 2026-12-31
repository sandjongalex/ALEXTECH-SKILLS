# Edge AI and TinyML

## Define the target

Identify the exact target before choosing a model:
- MCU, MPU, SoC, mobile processor, GPU, NPU, or FPGA and exact part/board.
- CPU architecture, clock, accelerator, supported operations, and runtime.
- RAM, flash, external memory, storage, and memory bandwidth.
- Toolchain, compiler, SDK, firmware framework, and supported model formats.
- Power source, duty cycle, thermal environment, connectivity, and update mechanism.

Use vendor datasheets, reference manuals, compiler/runtime documentation, and board-specific constraints. Do not infer available memory or accelerator support from a product family name.

## Resource budget

Measure rather than estimate where possible:
- Model weights and total artifact size.
- Peak activation/tensor arena memory.
- Stack, heap, buffers, and application overhead.
- Inference latency and sustained throughput.
- Energy per inference and average power.
- Temperature and performance under sustained operation.

Reserve memory and compute for the complete application, communication, logging, interrupts, and safety-related functions—not just the neural network.

## Optimization techniques

- **Quantization:** reduce numerical precision, commonly to integer formats where supported. Compare post-quantization accuracy and inspect calibration data representativeness.
- **Pruning:** remove selected parameters or structures; verify that the target runtime benefits from the resulting representation.
- **Distillation:** train a smaller student model to approximate a larger teacher; evaluate the student independently.
- **Input reduction:** reduce image dimensions, sample rate, or feature count only after assessing task impact.
- **Architecture selection:** prefer operations supported efficiently by the target runtime.

Optimization can change accuracy and output distributions. Re-evaluate each optimized artifact using the same held-out evaluation protocol.

## Runtime and conversion

Verify converter version, supported operators, tensor dimensions, layouts, quantization parameters, custom kernels, memory planner, and delegate/accelerator support. Conversion success is only a packaging milestone. Test the exact exported artifact on the target runtime and compare representative outputs to the reference implementation within justified tolerances.

## Embedded integration

Design inference as one component in a real-time application:
- Define task scheduling, deadlines, priorities, and buffer ownership.
- Avoid blocking critical tasks with long inference calls.
- Define behavior for missing, corrupted, or out-of-range sensor inputs.
- Manage camera/DMA buffers and tensor memory without unsafe lifetime assumptions.
- Bound queues and prevent stale data from accumulating.
- Monitor watchdog behavior, stack high-water mark, memory fragmentation, and thermal/power limits.

Do not let an ML prediction replace deterministic safety interlocks, emergency stops, or independently validated protection functions.

## Field validation and updates

Test under representative lighting, temperature, vibration, sensor variation, network loss, and long-duration operation. Compare field data with training assumptions and monitor drift where ground truth is available. Plan signed or integrity-checked artifacts, compatibility checks, staged updates, rollback, and recovery from interrupted updates.

## Go/no-go criteria

A deployment decision should include:
- Accuracy and critical error rates on representative target data.
- Peak RAM/flash and margin.
- Worst-case or suitably characterized latency.
- Energy and thermal behavior.
- Runtime stability and fault recovery.
- Update and rollback validation.
- Clear unsupported conditions and fallback behavior.

A model that fits in flash but exceeds RAM, misses deadlines, overheats, or fails under real sensor conditions is not deployable.
