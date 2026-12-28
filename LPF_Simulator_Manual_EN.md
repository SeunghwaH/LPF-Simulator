# LPF Simulator User Manual (EN)

> **File**: `LPF_Simulator.html` (100% Offline Single HTML File · No Installation Required)  
> **Author**: Paul Hyun  
> **License**: AGPL License

---

## 1. Overview

**LPF Simulator** is a standalone, browser-based signal analysis tool designed for air-gapped, security-zone, and field environments where internet access or software installation is restricted. Using only a modern web browser (Chrome, Edge, etc.), you can load sensor data (CSV / XLSX) and simulate **LPF, Median Pre-Filter, and Moving Average** parameters in real time.

* **Real-Time Linked Views**: Adjusting parameters ($T_s, f_c, N$, filter type) updates **Time domain**, **Histogram**, and **Frequency domain** charts and statistics simultaneously within milliseconds.
* **Ready for Deployment**: Once tuned, click **`Copy Code`** to copy ready-to-use **C / PLC (Structured Text) / Python** filter code directly into firmware or PLC logic.

---

## 2. Quick Start

1. Open `LPF_Simulator.html` in Chrome or Edge.
2. Drag & drop or click to load a data file (`.csv`, `.tsv`, `.txt`, `.xlsx`) into the center drop area or **1. Dataset** in the left panel.
   * Up to **1–3 empty leading rows** at the top of the file are automatically skipped so the first valid row is parsed as column labels.
   * If Column A is labeled `Timestamp`, `Time stamp`, or `Time Stamp`, it is automatically excluded from the signal channel list.
3. Click any signal column (`A`, `B`, `C`, ...) in **1. Dataset** to analyze it.
4. Set your sampling period $T_s$ in **2. Filter Parameters**, then tune $f_c$, `Median Pre-Filter`, and `Moving Avg Window N` while observing the charts and metrics.
5. Click **`Copy Code`** to copy the implementation code, or **`CSV export`** in the top header to save the filtered dataset.

---

## 3. Interface & Controls

### Top Header
* **`CSV export`**: Exports `Time_s`, `RAW`, `LPF`, and `LPF_MovAvg` for the currently selected channel as a CSV file.
* **`[Dark | Light]`**: Switches between Light (white/gray) and Dark (metallic gray) themes. Your theme and last-used parameters are automatically remembered in the browser.

### Left Sidebar
1. **1. Dataset (CSV / XLSX)**: File loader and selectable channel list.
2. **2. Filter Parameters**:
   * **LPF Type**: Choose between `1st-Order RC LPF` (-20 dB/dec) and `2nd-Order Butterworth LPF` (-40 dB/dec).
   * **Median Pre-Filter**: Spike/glitch rejection pre-filter (`Off`, `3`, `5`, `7`, `9` samples).
   * **Sampling Time $T_s$ (s)**: Data acquisition interval (e.g., `0.01` for 100 Hz).
   * **LPF Cutoff Freq $f_c$ (Hz)**: Cutoff frequency via logarithmic slider or numeric input.
   * **Moving Avg Window $N$ (0 = Off)**: Number of samples for moving average. **Set to `0` to turn Moving Average Off.**
   * **MovAvg Target**: Apply to the LPF output (`LPF + MovAvg`) or directly to the RAW input.
   * **Copy Code**: Copies the active filter pipeline (Median → LPF → MovAvg) as C, PLC (ST), or Python code with explicit equations and comments.
3. **3. Analysis Range (Hist · Freq)**: Sample range used for Histogram and Frequency domain calculations (`Full Range` or `Custom Range`).
4. **4. Visible Series**: Toggle visibility of `RAW`, `LPF`, and `LPF + MovAvg`.

### Chart Interactions (Time domain / Frequency domain)
* **Mouse Wheel (over plot)**: Zoom X-axis (time) in/out around the cursor.
* **Mouse Wheel (over Y-axis labels, or `Shift + Wheel`)**: Zoom Y-axis in/out (automatically switches Y-axis to `Manual` mode).
* **Click & Drag**: Zoom into the selected time region.
* **Double-Click or `Reset`**: Reset X/Y zoom and restore Y-axis `Auto` scaling.
* **Vertical Cursor**: Hovering displays a vertical dashed cursor with a floating badge to the right of the pointer showing the exact **time (s)** or **frequency (Hz) & magnitude**.
* **`Cursors A/B` (or `Alt + Click`)**: Place Cursor A (blue) and Cursor B (orange) on the Time domain chart to measure exact **$\Delta t$** (lag/duration) and **$\Delta y$** (amplitude change).
* **`Use Zoom as Range`**: Applies the current zoomed X window directly to **Analysis Range (`Custom Range`)** in one click.
* **Height Resize / `PNG` Export**: Drag the gray handle below any chart to adjust its height, or click **`PNG`** on any chart card to download the plot image.

---

## 4. Filter Theory Guide

### 4-1. LPF (Low-Pass Filter)
Physical measurements (temperature, pressure, flow, etc.) typically change slowly (**low-frequency** components), whereas electrical interference and mechanical vibration appear as rapid fluctuations (**high-frequency** noise). An LPF passes frequencies below the cutoff frequency ($f_c$) and attenuates noise above $f_c$.

#### ① 1st-Order RC LPF (1st-Order IIR, `-20 dB/dec`)
The standard discrete-time exponential low-pass filter:
$$\tau = \frac{1}{2\pi f_c}, \qquad \alpha = \frac{T_s}{\tau + T_s}, \qquad y[n] = (1 - \alpha)\,y[n-1] + \alpha\,x[n]$$
* **Pros**: Extremely lightweight for MCUs and PLCs, with **zero overshoot** on step changes.
* **Cons**: Gentle high-frequency roll-off (`-20 dB/dec`, i.e., 1/10 amplitude per decade above $f_c$).

#### ② 2nd-Order Butterworth LPF (2nd-Order IIR, `-40 dB/dec`)
A 2nd-order Butterworth filter discretized via the Bilinear Transform.
* **Pros**: Maximally flat passband ($f < f_c$) with **twice the high-frequency attenuation slope** of a 1st-order LPF (`-40 dB/dec`, i.e., 1/100 amplitude per decade above $f_c$).
* **Cons**: Introduces a slight **~4.3% overshoot** on sharp step inputs and slightly more phase lag than a 1st-order filter at the same $f_c$.

---

### 4-2. Median Pre-Filter
A non-linear filter that sorts the most recent $M$ samples ($3, 5, 7, 9$) and outputs the **middle value**.

* **Why place it before the LPF?**
  * Single-sample or brief **spikes/glitches (outliers)** caused by EMI, contact bounce, or communication errors get smeared into a long tail when fed directly into an LPF or moving average.
  * Placing a Median filter **ahead of the LPF** eliminates impulsive spikes completely while preserving sharp, legitimate step edges without blurring them.
* **Sizing Tip**: Use `3` for 1-sample spikes or `5` for 2-sample consecutive glitches. (Group delay: $\frac{(M-1)T_s}{2}$)

---

### 4-3. Moving Average Filter
A finite impulse response (FIR) filter that computes the arithmetic mean of the most recent $N$ samples:
$$y_{\text{mov}}[n] = \frac{1}{N}\sum_{k=0}^{N-1} u[n-k]$$
* **Pros**: Reduces random (white) noise standard deviation by roughly $\frac{1}{\sqrt{N}}$, and creates deep notches that cancel periodic interference at integer multiples of $f = \frac{1}{N \cdot T_s}$.
* **Trade-off**: Adds linear group delay of $\frac{(N-1)T_s}{2}$. If the LPF alone meets your noise target, set **`N = 0` (Off)** to avoid unnecessary lag.

---

## 5. Why Analyze Each Tab?

Filter tuning is always a trade-off between **noise suppression** and **response speed (lag)**. Each tab evaluates a different dimension of this trade-off:

### ① Time domain & Detail View
* **Why analyze it?**
  * Aggressive filtering (low $f_c$ or large $N$) makes steady-state signals look smooth, but introduces **phase lag** during real transitions (e.g., thermal ramps or pressure steps). In closed-loop control (PID), excessive lag degrades stability and causes overshoot.
* **What to check**:
  * Zoom into a step or ramp in **Detail View** and use **`Cursors A/B`** to verify that the actual lag ($\Delta t$) between `RAW` and `LPF` stays within your control loop's budget.

### ② Histogram & Statistics Summary
* **Why analyze it?**
  * Visual inspection of waveforms is subjective. Analyzing a steady-state segment with histograms and summary statistics **quantifies** exactly how tightly the filtered signal clusters around its true value.
* **What to check**:
  * Zoom into a steady-state region and click **`Use Zoom as Range`**.
  * Verify that **P-P (Max − Min)**, **Std Dev ($\sigma$)**, and **Noise Reduction (%)** meet your sensor accuracy specification.
  * Keep `Shared X-Axis` enabled to visually compare how much narrower the distribution becomes from `RAW` → `LPF` → `LPF + MovAvg`.

### ③ Frequency domain (FFT)
* **Why analyze it?**
  * Noise that looks purely random in the time domain often contains **concentrated periodic interference** (motor rotation, fan vibration, 50/60 Hz mains hum, inverter switching) when viewed in the frequency domain.
* **What to check**:
  * Check the automatically detected **Top 3 RAW Peaks** to identify dominant interference frequencies.
  * Set **$f_c$ above your true physical signal bandwidth and below the dominant noise peaks** to achieve maximum noise rejection with minimum phase lag.
  * Switch Y-Scale to `dB (20·log10)` to clearly compare the `-20 dB/dec` (1st-order RC) vs `-40 dB/dec` (2nd-order Butterworth) high-frequency roll-off.

---

## 6. Recommended Field Tuning Workflow

1. **Inspect Frequency domain**: Select a steady-state window (`Use Zoom as Range`) and note the Top 3 noise peak frequencies.
2. **Check for Spikes**: If sharp single-sample glitches appear in Time domain, enable `Median Pre-Filter` (`3` or `5`).
3. **Set Initial $f_c$**: Lower $f_c$ below the dominant noise peaks until Histogram **P-P / Std Dev** meets your target.
4. **Verify Lag**: Measure actual response lag ($\Delta t$) on a transient edge using `Cursors A/B`.
   * If lag is too large, try raising $f_c$ slightly and switching to **2nd-Order Butterworth** for steeper attenuation.
   * Keep `Moving Avg N = 0 (Off)` if LPF alone is sufficient; otherwise increase $N$ gradually only as needed.
5. **Deploy Code**: Click **`Copy Code`** (C / PLC ST / Python) and integrate directly into your controller.

---

## 7. Notes & Best Practices
* **Nyquist Limit**: $f_c$ must always be strictly less than half the sampling frequency ($f_s / 2 = \frac{1}{2T_s}$).
* **Startup Initialization**: In firmware/PLC code, leaving `y_old` (or `x1, x2, y1, y2`) initialized at `0` causes an artificial ramp from zero on startup. Always initialize filter states with the **first valid sensor sample**.
* **Offline Privacy**: All computations run strictly inside your local browser memory—no data is ever transmitted externally.
