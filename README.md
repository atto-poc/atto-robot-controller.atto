# atto-robot-controller.atto

Simulated robot joint control with sensor inputs, bounded feedback loops and actuator command state.

## Proof of concept

Run a virtual joint through a setpoint change and verify command limits and repeatable control timing.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Track a bounded synthetic position trajectory in simulation only.

### Architecture
- simulated sensor
- control loop
- actuator model
- safety state

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Control outputs bounded; invalid sensor input triggers modeled safe state.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Virtual plant, sensor adapter, controller state, bounded actuator simulator. Explicit ownership, typed interfaces and bounded queues.

### Algorithm and implementation order
Use simulation only; implement fixed-step control of a simple bounded plant with saturation and safe stopped state; virtual clock and watchdog, no real hardware deployment.

### Executable acceptance workload
Track synthetic setpoint, inject sensor dropout and missed tick, confirm simulated output remains bounded and stops on timeout.

### Formal obligations
Bounded output, deadline miss handling and safe simulated state under stated plant assumptions. Document bounds, assumptions and counterexamples.

### Benchmark
Tick jitter, tracking error and allocations. Pin source/compiler SHAs, workload and executed runner; measure allocations and peak memory.

### Delivery gates
1. Deterministic Atto fixture and negative tests.
2. Actual guest integration and bounded-resource/failure tests.
3. Formal checks and applicable backend parity; report unsupported and NOT_EXECUTED explicitly. AOT and zero-guest-GC require measured evidence.
<!-- /atto-poc-implementation-v2 -->
