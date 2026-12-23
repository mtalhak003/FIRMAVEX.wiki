
# FIRMAVEX Architecture

FIRMAVEX is an offline-first embedded-system testing platform that combines firmware emulation, HDL simulation, supervised execution, and reproducible evidence reporting.

## System Overview

The platform consists of five primary layers:

### 1. Desktop Interface

**Technology:** Python and PySide6/Qt

Provides project configuration, testing controls, progress reporting, result inspection, reproduction workflows, and report exports.

Source: [`firmavex/desktop/`](https://github.com/mtalhak003/FIRMAVEX/tree/product/desktop-batch11/firmavex/desktop)

### 2. Testing and Orchestration

**Technology:** Python

Coordinates supported test requests, validates configurations, supervises execution, enforces resource limits, and collects results.

Source: [`firmavex/product/`](https://github.com/mtalhak003/FIRMAVEX/tree/product/desktop-batch11/firmavex/product)

### 3. Processor and HDL Backends

FIRMAVEX currently supports three bounded testing environments:

- **ARM Cortex-M3:** QEMU MPS2-AN385 with GDB for compatible symbolized ELF firmware.
- **RISC-V RV32:** QEMU virtual machine with GDB for documented input-vector firmware observations.
- **Verilog:** Icarus Verilog for supported self-contained testbenches.

Source: [`firmavex/backends/`](https://github.com/mtalhak003/FIRMAVEX/tree/product/desktop-batch11/firmavex/backends)

### 4. Evidence and Reporting

Execution results can include recorded inputs, runtime metadata, outcome classifications, diagnostics, logs, and generated artifacts.

Supported workflows provide saved-result inspection, reproduction where applicable, report exports, and integrity verification.

Evidence is scoped to the documented software execution environment. It does not prove physical hardware equivalence.

### 5. Automated Verification

GitHub Actions runs automated tests and packaging checks against specific source commits.

CI success establishes only the checks actually performed for that revision. Interactive desktop qualification and independent-host research replication require separate evidence.

[View GitHub Actions](https://github.com/mtalhak003/FIRMAVEX/actions)

## Simplified Execution Workflow

1. Select a supported testing backend.
2. Choose a trusted and compatible firmware image or Verilog testbench.
3. Validate the configuration and runtime tools.
4. Execute the bounded test under the supported software environment.
5. Inspect the recorded result and diagnostics.
6. Reproduce supported observations or review saved evidence.
7. Export reports and verify artifact integrity.

## Engineering and Security Boundaries

FIRMAVEX currently does not claim:

- Universal execution of arbitrary MCU firmware.
- Physical hardware or FPGA validation.
- Complete-path verification or general correctness guarantees.
- Security isolation for hostile or unknown workloads.
- Production qualification from CI success alone.

## Technical References

- [FIRMAVEX Repository](https://github.com/mtalhak003/FIRMAVEX)
- [Architecture Documentation](https://github.com/mtalhak003/FIRMAVEX/tree/product/desktop-batch11/docs/architecture)
- [Desktop Guide](https://github.com/mtalhak003/FIRMAVEX/blob/product/desktop-batch11/docs/product/unified-desktop.md)
- [Backend Contracts](https://github.com/mtalhak003/FIRMAVEX/blob/product/desktop-batch11/docs/product/universal-backends.md)
- [Engineering History](https://github.com/mtalhak003/FIRMAVEX/blob/product/desktop-batch11/docs/product/development-progress.md)

---

**Project status:** Active development. Trusted Linux beta acceptance remains pending.
