# SDP-OpenLane

## Establishing and Optimizing an RTL-to-GDSII Workflow with OpenLane

Senior design project in the **Reconfigurable Space Computing Lab (RSCL)** at **California State Polytechnic University, Pomona**.

This project develops practical experience in application-specific integrated circuit (ASIC) design, from register-transfer-level (RTL) descriptions to Graphic Data System II (GDSII) layouts. The work combines functional verification, implementation automation, architectural revision, and interpretation of physical-design results.

RC4 served as the initial learning vehicle. The next focus is **THOTH**, a dedicated ChaCha20 processor proposed for NASA ORBIT, with selective protection of security-critical state against modeled radiation-induced faults.

Read the [project report (PDF)](resources/SDP_IEEE_Report_Ben_Robles.pdf) for the complete methodology, revision comparisons, physical-design analysis, and references.

**Current RC4 recommendation: use tuned V5.** V6 is retained as an unsuccessful write-path experiment. THOTH is proposed development work; the RC4 results do not establish its performance or fault tolerance.

## Repository Guide

| Location | Contents |
|---|---|
| [Project report](resources/SDP_IEEE_Report_Ben_Robles.pdf) | IEEE-format report: *Establishing and Optimizing an RTL-to-GDSII Workflow with OpenLane*. |
| [RC4 sources](rc4/sources/) | V1–V6 RTL, supporting array modules, and [revision notes](rc4/sources/README.md). |
| [cocotb verification](rc4/simulation/cocotb/) | Python tests and [passing logs for V1–V6](rc4/simulation/cocotb/results/). |
| [SystemVerilog verification](rc4/simulation/systemverilog/) | Initial testbench, reference-vector generator, and example vectors. |
| [OpenLane configurations](rc4/openlane/configs/) | Archived configurations for each revision, including initial and tuned V5. |
| [Implementation results](rc4/openlane/results/) | Per-revision metrics and an additional V3 experiment. |
| [Additional evidence](rc4/openlane/additional%20evidence/) | Resolved configuration exports and tuned V5 lint diagnostics. |
| [Metrics parser](automation/parse-metrics/) | Interactive summaries and CSV exports for OpenLane metrics. |
| [Clock-period sweep prototype](automation/sweep-config/) | Experimental clock-period search using setup-violation count. |
| [NASA ORBIT](nasa%20orbit/) | [THOTH Phase 1 proposal](nasa%20orbit/ProximaCentauriB_ORBITSpace_Phase1_Overview.pdf) and submission notes. |
| [Project presentation](resources/SDP_%20Presentation.pdf) | Project objectives, workflow, progress, and planned work. |

## Development Workflow

The implementation environment uses Linux, Nix, OpenLane, and the SKY130 process design kit, managed through Volare. The investigated RC4 implementations use the `sky130_fd_sc_hd` standard-cell library and OpenLane's Classic flow.

The workflow covers:

1. RTL inspection and functional verification with cocotb, Icarus Verilog, and reference ciphertext.
2. Synthesis with Yosys, followed by floorplanning, power planning, placement, clock-tree synthesis, routing, and parasitic extraction.
3. Timing, electrical, design-rule checking (DRC), layout-versus-schematic (LVS), and antenna analysis.
4. Revision of the architecture or configuration, followed by verification and comparison of the resulting reports.

OpenROAD, Magic, and KLayout provide implementation and inspection capabilities within the flow. Python supports verification, metrics processing, and experimental orchestration.

## RC4 Architecture Revisions

RC4's 256-byte permutation array is small in capacity but demanding when implemented as standard cells with several indexed accesses in one clock. It provides a useful test of read multiplexers, write decoding, fanout, and multicycle scheduling. The array is implemented with flip-flops and selection logic in these experiments; banking does not create an SRAM macro.

| Revision | Main change | Steady-state clocks per output byte |
|---|---|---:|
| V1 | Original implementation with several indexed array accesses per cycle. | 1 |
| V2 | Sequential array initialization and six-clock key-scheduling iterations. | 1 |
| V3 | Shared array read/write access and multicycle byte generation. | 8 |
| V4 | Registered read addresses with separate address and capture states. | 11 |
| V5 | Hierarchical array partitioning into eight 32-entry banks. | 11 |
| V6 | Separate write logic and write buses for each bank. | 11 |

Serializing access simplified the mapped logic and reduced routing demand, at the cost of more clocks per byte. V6 did not improve the schedule and introduced 21 hold violations, greater area, and more wire than tuned V5. See the [V6 comparison](rc4/sources/v6/README.md).

## Preferred Physical Result: Tuned V5

The preferred implementation combines V5 banking with electrical-repair, clock-tree, fanout, and antenna-repair configuration changes.

| Metric | Tuned V5 |
|---|---:|
| Clock-period constraint | 25 ns |
| Instance count | 10,795 |
| Instance area | 118,187 µm² |
| Total routed wirelength | 267,465 µm |
| Maximum slew / capacitance violations | 0 / 0 |
| Setup / hold violations | 0 / 0 |
| Routing DRC / KLayout DRC / LVS errors | 0 / 0 / 0 |
| Maximum fanout violations | 9 |
| Antenna-violating nets | 1 |

Relative to the recorded V1 baseline, tuned V5 reduces instance area by **59.8%** and routed wirelength by **87.9%**. These results combine architectural, constraint, and tuning changes: V1 uses a 60-ns clock constraint and 30%/40% core-utilization/placement-density targets, while tuned V5 uses 25 ns and 50%/70%. The full improvement cannot be attributed to RTL changes alone.

At 11 clocks per byte and the 25-ns constraint, V5's nominal byte interval is **275 ns**, or **3.64 MB/s** without backpressure. This is a schedule-based calculation that excludes initialization and key scheduling, not a measured maximum throughput.

The remaining fanout and antenna results mean tuned V5 is the preferred educational implementation, with physical issues still to resolve before fabrication. The [tuned configuration](rc4/openlane/configs/v5_tuned_config.json) and [metrics](rc4/openlane/results/v5_tuned_metrics.csv) preserve the result.

## Functional Verification

Cocotb is the principal verification environment. The tests generate reference ciphertext in Python, drive the key and plaintext interfaces, apply reset, and compare every captured ciphertext byte. The SystemVerilog testbench provided the initial transaction and waveform-debugging environment.

Archived logs record passing comparisons for all six revisions: an 11-byte message and a 50-byte message, with a reset between transactions. These checks support the recorded cases; exhaustive coverage of key lengths, message lengths, and hold/stop behavior has not been established. The cocotb tests use a 4-ns simulation clock, separate from the physical-design clock constraints above.

## Automation

The **metrics parser** summarizes timing, electrical violations, area, utilization, routing, power, DRC, and LVS results. It supports a single metrics file or recursive discovery across run directories, with terminal output or timestamped CSV export.

From the repository root:

```bash
python3 automation/parse-metrics/parse-metrics.py
```

The parser expects OpenLane input CSVs with `Metric` and `Value` columns. Files under `rc4/openlane/results/` are already processed summaries and use a different schema.

The **clock-period sweep prototype** varies only `CLOCK_PERIOD`, using setup-violation count to narrow a passing/failing interval. It remains an unfinished experiment: evaluating each physical result required substantially more analysis than a binary timing outcome, so its usefulness during the RC4 investigation was limited.

## Working With the Archived Designs

Physical implementation requires a configured OpenLane/SKY130 environment. Simulation requires Icarus Verilog, cocotb, the Python `cryptography` package, and a local runner configured for the selected top module and RTL files.

The archived OpenLane configurations use `dir::` source paths relative to the configuration file. Before rerunning a design, place the selected configuration beside its referenced RTL files or update `VERILOG_FILES` to match the local directory layout. For V5, include `rc4_v5.v`, `sarray_block.v`, and `sarray.v`.

Preserve the selected configuration, resolved settings, verification results, and implementation metrics together when recording a new experiment.

## THOTH and Next Steps

**THOTH: Radiation-Aware Stream Encryption Silicon for CubeSat Downlinks** is the team's accepted NASA ORBIT proposal. It builds on the verification, resource sharing, scheduling, and physical-analysis experience gained with RC4.

The proposed work compares dedicated ChaCha20 datapaths and protection strategies for persistent key, nonce, and block-counter state. Planned evaluation includes area, energy per byte, throughput, and fault consequences. A verified baseline will precede architectural and fault-protection comparisons, with LibreLane implementation and automated evidence collection planned in the proposal.

Fabricating a chip remains a stretch goal, through either THOTH or another RSCL design. Planned work also includes assisting with verification of previously fabricated RSCL chips when they arrive.

## Attribution

Project work and documentation by **Ben Robles**, with guidance from **Dr. Mohammed Aly** and RSCL.

The original RC4 implementation is by [Matthias Konrath](https://github.com/matthiaskonrath/rc4-verilog). Its MIT license and attribution are retained in the derived RTL. THOTH was proposed by **Team Proxima Centauri b**.
