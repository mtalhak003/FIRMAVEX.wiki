
# FIRMAVEX — Embedded Systems Testing Platform

**Offline-first firmware testing, simulation, failure discovery, and reproducible engineering evidence.**

Welcome to the FIRMAVEX technical wiki.

FIRMAVEX is an engineering and research project focused on controlled, repeatable testing of embedded firmware and digital designs.

The platform combines firmware execution, automated testing, failure reproduction, and evidence reporting through a Python-based system with a desktop interface.

> **Development status:** FIRMAVEX is under active development. The trusted Linux beta candidate has not yet received final acceptance approval. Software emulation and simulation do not establish physical hardware correctness or security isolation.

## Supported Testing Backends

### ARM Cortex-M3

- **Technology:** QEMU + GDB
- **Target:** Supported Cortex-M3 MPS2 configuration
- **Capabilities:** Firmware execution, configured failure discovery, reproduction, and evidence reporting.

### RISC-V RV32

- **Technology:** QEMU + GDB
- **Target:** Supported RV32 virtual machine configuration
- **Capabilities:** Controlled firmware execution, input-vector observations, and result reporting.

### Verilog HDL

- **Technology:** Icarus Verilog (`iverilog` and `vvp`)
- **Input:** Supported self-contained testbench
- **Capabilities:** Compilation, simulation, verdict collection, and waveform evidence when generated.

**Limitations:** Arbitrary microcontrollers, unspecified boards and peripherals, VHDL, physical FPGA execution, and hardware-in-the-loop testing are not currently supported.

## Technical Architecture

FIRMAVEX combines several engineering technologies:

- **Python:** Application logic, orchestration, automation, and reporting.
- **PySide6 / Qt:** Desktop graphical interface.
- **QEMU:** Embedded processor emulation.
- **GDB:** Firmware debugging and runtime observation.
- **Icarus Verilog:** Digital-design simulation.
- **GitHub Actions:** Continuous integration and automated verification.

[Explore the architecture documentation](https://github.com/mtalhak003/FIRMAVEX/tree/product/desktop-batch11/docs/architecture)

## Documentation

- [FIRMAVEX Repository](https://github.com/mtalhak003/FIRMAVEX)
- [Documentation Index](https://github.com/mtalhak003/FIRMAVEX/blob/product/desktop-batch11/docs/README.md)
- [Engineering Development History](https://github.com/mtalhak003/FIRMAVEX/blob/product/desktop-batch11/docs/product/development-progress.md)
- [Historical Audit and Evidence](https://github.com/mtalhak003/FIRMAVEX/tree/product/desktop-batch11/docs/development)
- [Supported Backend Contracts](https://github.com/mtalhak003/FIRMAVEX/blob/product/desktop-batch11/docs/product/universal-backends.md)
- [Desktop Application Guide](https://github.com/mtalhak003/FIRMAVEX/blob/product/desktop-batch11/docs/product/unified-desktop.md)

The version-controlled repository documentation remains the authoritative technical source. This wiki provides an accessible introduction and navigation.

## Engineering Development and Roadmap

FIRMAVEX has progressed through research, firmware testing, automated verification, desktop development, and controlled beta acceptance.

The earlier engineering-history audit preserves its original historical cutoff. Subsequent development batches and acceptance findings are being organized through traceable updates.

**Current engineering priorities:**

1. Resolve intermittent desktop GUI unresponsiveness.
2. Extend engineering-history documentation through Batch 55.
3. Complete trusted Linux beta acceptance.
4. Obtain independent-host research replication evidence.
5. Improve supported-platform qualification and release documentation.

[View FIRMAVEX Issues](https://github.com/mtalhak003/FIRMAVEX/issues)

[View Engineering History Update — Issue #20](https://github.com/mtalhak003/FIRMAVEX/issues/20)

## Testing and Release Status

FIRMAVEX has recorded successful ARM, RISC-V, and Verilog workflows in supported software environments, including failure reproduction, cancellation, recovery, and integrity verification.

However:

- Linux desktop GUI reliability remains under investigation.
- Native Windows execution and distribution require separate qualification.
- Hostile or unknown workloads are not supported as security-isolated execution.
- Independent second-host research replication remains outstanding.
- Simulation results do not establish physical hardware equivalence.
- A passing test does not prove general firmware or hardware correctness.

**Current Linux beta decision: NO-GO pending outstanding acceptance requirements.**

[Linux Beta Acceptance — Issue #18](https://github.com/mtalhak003/FIRMAVEX/issues/18)

[GUI Reliability Investigation — Issue #19](https://github.com/mtalhak003/FIRMAVEX/issues/19)

[Independent Replication — Issue #17](https://github.com/mtalhak003/FIRMAVEX/issues/17)

## Contributing and Feedback

Developers, students, researchers, and embedded-systems engineers are welcome to explore the source code and documentation.

For bugs, proposed improvements, or technical questions, use the repository's Issues and Discussions features where available.

Please review the supported testing contracts and limitations before executing firmware or simulations.

**Repository:** https://github.com/mtalhak003/FIRMAVEX

---

*FIRMAVEX — Advancing reproducible embedded-system testing through controlled software experimentation.*
