# Appendix: Full Benchmark Data & Additional Plots

## Complete 6T vs. 8T Quantitative Comparison (GPDK 90nm, 1.2V)

| Parameter | 6T SRAM (Nominal) | 8T SRAM (Nominal) | Notes |
| :--- | :---: | :---: | :--- |
| Technology Node & Supply | GPDK 90nm (1.2V) | GPDK 90nm (1.2V) | Matched baseline process |
| Transistor Count | 6 Transistors | 8 Transistors | +33% device count for read isolation |
| Driver NMOS (`NM0`, `NM1`) | 400nm / 100nm (`W/L = 4.0`) | 400nm / 100nm (`W/L = 4.0`) | Cell Ratio `Beta = 2.0` |
| Load PMOS (`PM0`, `PM1`) | 200nm / 100nm (`W/L = 2.0`) | 200nm / 100nm (`W/L = 2.0`) | Pull-Up Ratio `Gamma = 1.0` |
| Access NMOS (`NM2`, `NM3`/`NM5`) | 200nm / 100nm (`W/L = 2.0`) | 200nm / 100nm (`W/L = 2.0`) | Symmetric transfer gates |
| Read Stack (`NM6`, `NM7`) | N/A | 300nm / 100nm (`W/L = 3.0`) | Isolated single-ended read path |
| Hold Static Noise Margin | 310.27 mV | 310.24 mV | Equivalent retention stability |
| Read Static Noise Margin | 102.29 mV | **310.24 mV** | **3.03x higher Read SNM** |
| Read SNM Degradation | 67.03% Collapse | **0.00%** | Complete read-disturb elimination |
| Write Margin (`VDD - Vflip`) | N/A (Symmetrical) | **60.00 mV** (`Vflip = 1.140V`) | Verified without write-assist |
| Write Access Time (`TWA`) | 110.0 ps (Est.) | **101.53 ps** | 50% WWL to 50% Node Q |
| Read Access Time (`TRA`) | 28.5 ps (Diff.) | **1.76 ps** | **16.2x faster read sensing** |
| Standby Leakage Power (27C) | 0.340 uW | 0.397 uW | +16.7% due to 2 extra NMOS |
| Average Dynamic Power (27C) | 2.150 uW | **1.997 uW** | Single-ended RBL reduces precharge |
| Read Power-Delay Product (PDP) | 0.061 fJ | **0.0080 fJ (8.0 aJ)** | **7.6x lower read energy** |

---

## Additional Simulation Plots

| Write Margin Dynamic Sweep | Power & Multi-Temperature Corners (-40C to 125C) |
| :---: | :---: |
| <img src="../assets/graphs/write_margin_sweep.png" width="400" alt="8T Write Margin Sweep"> | <img src="../assets/graphs/power_temperature_corners.png" width="400" alt="Power and Temperature Corners"> |
| *8T single-ended write sweep: `Vflip = 1.140 V`, `WM = 60.00 mV`.* | *Supply current waveforms and power scaling across -40C, 27C, and 125C.* |
