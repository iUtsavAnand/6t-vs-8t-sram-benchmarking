# 6T vs. 8T Decoupled SRAM Benchmarking (90nm CMOS)

Transistor-level characterization and oxide-breakdown reliability study comparing conventional 6T SRAM against a decoupled 8T SRAM cell in Cadence Virtuoso (GPDK 90nm, 1.2V) to eliminate read-disturb failures.

[![Process](https://img.shields.io/badge/Process-GPDK_90nm_CMOS-1E293B?style=flat-square)](hardware/SRAM_Master_Pipeline.m)
[![Supply](https://img.shields.io/badge/VDD-1.2V-0F766E?style=flat-square)](hardware/results/SRAM_Performance_Metrics_Summary.csv)
[![EDA](https://img.shields.io/badge/EDA-Cadence_Virtuoso_&_Spectre-B45309?style=flat-square)](assets/images/sram_8t_schematic.png)
[![Analysis](https://img.shields.io/badge/Analysis-MATLAB_R2024b-1D4ED8?style=flat-square)](hardware/SRAM_Master_Pipeline.m)
[![License](https://img.shields.io/badge/License-MIT-475569?style=flat-square)](LICENSE)

<p align="center">
  <img src="assets/images/sram_8t_schematic.png" width="750" alt="Authentic Cadence Virtuoso 8T Decoupled SRAM Schematic (GPDK 90nm)">
</p>

## Key Results at a Glance

| Metric | Result | Significance |
| :--- | :--- | :--- |
| **Read Static Noise Margin** | **310.24 mV** (8T) vs. 102.29 mV (6T) | **3.03x** higher read stability; **0.00%** disturb vs. 67.03% collapse in 6T |
| **Read Access Delay (`TRA`)** | **1.76 ps** (8T) vs. 28.50 ps (6T) | **16.2x** faster sensing via isolated single-ended read bitline (`RBL`) |
| **Read Power-Delay Product** | **0.0080 fJ** (8T) vs. 0.0610 fJ (6T) | **7.6x** lower read energy per operation (1.997 uW avg power at 27C) |
| **Write Margin (`VDD - Vflip`)** | **60.00 mV** (`Vflip = 1.140 V`) | Reliable state flipping without boosted wordline assist circuits |
| **Oxide Breakdown Limit** | **100 kOhm** warning / **10 kOhm** failure | Identifies ECC intervention boundary before **-81.13%** SNM collapse |

## System Architecture

- **6T Core Latch:** Cross-coupled inverters (`NM0/1: 400/100nm`, `PM0/1: 200/100nm`) with `Beta = 2.0` and `Gamma = 1.0`, where shared bitlines inject ~180 mV into the storage node during reads.
- **8T Decoupled Read Buffer:** Adds an isolated 2-transistor stack (`NM6/7: 300/100nm`) gated solely by storage node `Q`, keeping `Delta VQ = 0 mV` across read cycles.
- **Spectre ADE L Testbenches:** Extracts DC transfer curves, write margin sweeps, transient delays (`TWA`, `TRA`), temperature corners (`-40C` to `125C`), and TDDB shunt faults (`R_GD`).
- **MATLAB Seevinck Pipeline:** Applies 45-degree coordinate rotation to VTC curves to compute exact inscribed-square SNMs and export summary metrics.

```mermaid
graph LR
    A[6T & 8T GPDK 90nm Schematics] -->|Cadence Virtuoso| B[Spectre ADE L Sweeps]
    B -->|DC, Transient, Corners, TDDB| C[MATLAB Seevinck Pipeline]
    C -->|SNM, Timing, Power, PDP| D[Benchmark CSVs & Plots]
```

## Visual Proof & Benchmarks

| Baseline 6T Cell Schematic (Cadence Virtuoso) | Hold vs. Read SNM (Seevinck Butterfly) |
| :---: | :---: |
| <img src="assets/images/sram_6t_schematic.png" width="400" alt="6T SRAM Cadence Schematic"> | <img src="assets/graphs/snm_butterfly_comparison.png" width="400" alt="SNM Butterfly Comparison"> |
| *Conventional 6T SRAM cell in Cadence Virtuoso (GPDK 90nm).* | *6T Read SNM collapses by 67.03%, while 8T preserves 310.24 mV (0% loss).* |

| Transient Access Delays (`TWA` & `TRA`) | 4-Stage Gate-Oxide Breakdown (TDDB) |
| :---: | :---: |
| <img src="assets/graphs/transient_access_timing.png" width="400" alt="Transient Timing Waveforms"> | <img src="assets/graphs/tddb_oxide_breakdown.png" width="400" alt="TDDB Oxide Breakdown"> |
| *4-channel Spectre waveforms showing `101.53 ps` write and `1.76 ps` read access.* | *SNM holds at `1 MOhm` (-0.8%), warns at `100 kOhm` (-8.0%), fails at `10 kOhm` (-81.1%).* |

See [docs/appendix.md](docs/appendix.md) for the full 13-parameter benchmark table, write-margin sweep, and multi-temperature power corner plots.

## Repository Structure

```text
.
├── README.md                              # Project overview and headline benchmarks
├── LICENSE                                # MIT License
├── .gitignore                             # Excludes local builds, reports, and dumps
├── assets/
│   ├── images/                            # Cadence Virtuoso 6T and 8T schematics
│   └── graphs/                            # MATLAB & Spectre simulation plots
├── hardware/
│   ├── SRAM_Master_Pipeline.m             # MATLAB Seevinck SNM and metric extractor
│   ├── data/                              # Spectre DC, transient, corner, and TDDB CSVs
│   └── results/                           # Extracted benchmark summary CSV tables
└── docs/
    └── appendix.md                        # Full comparison table and secondary plots
```

## Quick Start

### 1. Hardware Simulation (Cadence Virtuoso & Spectre ADE L)
1. Open `GPDK 90nm` schematics in Cadence Virtuoso (`VDD = 1.2 V`, `Beta = 2.0`, `Gamma = 1.0`).
2. Run DC sweeps (`0 V` to `1.2 V`), transient pulses (`2 ns` window), and temperature corners (`-40C`, `27C`, `125C`) to export `.csv`/`.vcsv` traces into `hardware/data/`.

### 2. Metric & Plot Extraction (MATLAB R2024b)
```matlab
cd hardware
run('SRAM_Master_Pipeline.m')
```
This regenerates the Seevinck SNM butterfly curves, timing delays, power corners, TDDB collapse profiles, and summary CSVs in `hardware/results/`.

## License

Released under the [MIT License](LICENSE).
