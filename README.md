# LPF Simulator

An offline, single-file web application for real-time **Low-Pass Filter (LPF)**, **Median Pre-Filter**, and **Moving Average** simulation and evaluation on sensor data.

Built for air-gapped and field environments—no installation or internet connection required. Just open `LPF_Simulator.html` in any modern browser (Chrome, Edge, etc.).

## Key Features
- **100% Offline Single HTML**: Drop or open `.csv`, `.tsv`, `.txt`, or `.xlsx` files directly in the browser (automatically skips 1–3 empty leading rows and ignores Column A `Timestamp`).
- **Real-Time Filtering**:
  - **1st-Order RC LPF** (`-20 dB/dec`) & **2nd-Order Butterworth LPF** (`-40 dB/dec`)
  - **Median Pre-Filter** (`Off / 3 / 5 / 7 / 9` samples) for spike/glitch rejection
  - **Moving Average** (`N = 0` for Off)
- **Linked Analysis Views**:
  - **Time domain & Detail View**: Mouse-wheel X/Y zoom, vertical time cursor, and oscilloscope-style **A/B Cursors** ($\Delta t$, $\Delta y$).
  - **Histogram & Statistics**: Real-time Min, Max, P-P, Mean, Variance, Std Dev, and Noise Reduction (%).
  - **Frequency domain (FFT)**: Interactive spectrum with automatic Top 3 noise peak detection.
- **Export & Code Generation**: Export filtered signals as CSV, save charts as PNG, and copy ready-to-use **C / PLC (Structured Text) / Python** code snippets.

## Files
- `LPF_Simulator.html` — Standalone offline simulator application
- `LPF_Simulator_Manual_EN.md` — User manual (English)
- `LPF_Simulator_Manual_KR.md` — User manual (Korean)
- `SampleData.csv` — Sample 3-channel dataset (`Data1`: measured steady-state, `Data2`: periodic 6 Hz & 18 Hz noise, `Data3`: step response + drift)

## Author & License
- **Author**: Paul Hyun
- **License**: GNU Affero General Public License v3.0 (AGPL-3.0) — see `LICENSE` for details.
