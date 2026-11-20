# CEE181

CEE 181 Final Project

# On-Ramp Bottleneck \& ALINEA Ramp Metering Simulation

**Authors:** Joseph Augello \& Kel Yu (CEE 181: Traffic Systems and Operations)  
An interactive, single-file microscopic traffic simulation modeling single-lane highway bottleneck dynamics, stochastic driver heterogeneity via the **Intelligent Driver Model (IDM)**, real-time **Greenshields capacity estimation**, and closed-loop **ALINEA local ramp metering**.

\---

## Quick Start

1. Download `onramp\\\_sim\\\_updated\\\_10.html` from this repository.
2. Open the file directly in any modern web browser (Chrome, Firefox, Edge, or Safari)—no build tools, server, or external dependencies are required.

## Corridor Geometry \& Detectors

* **Mainline Highway:** $5250\\text{ m}$ single-lane uni-directional corridor ($x \\in \[0, 5250]\\text{ m}$).
* **On-Ramp \& Merge Lane:** $400\\text{ m}$ on-ramp ($x \\in \[1350, 1750]\\text{ m}$) feeding a $250\\text{ m}$ parallel merge lane ($x \\in \[1750, 2000]\\text{ m}$).
* **Ramp Meter Signal:** Located at the merge stop line ($x = 1750\\text{ m}$).
* **Inductive Loop Detectors ($2.0\\text{ m}$ coils):**

  * **Sensor 1 ($x = 1350\\text{ m}$):** Monitors on-ramp entry occupancy ($o\_{\\text{in}}$) to trigger spillback queue overrides.
  * **Sensor 2 ($x = 2400\\text{ m}$):** Located $400\\text{ m}$ downstream of the merge end; measures downstream occupancy ($o\_{\\text{out}}$), flow, and spot speed for ALINEA feedback.
* **Fundamental Diagram Sampling Zone:** $x \\in \[2250, 3250]\\text{ m}$ (30-second flow–density samples).

\---

## Key Features \& Telemetry

* **Dual Road Views:** Full-corridor overview (cars drawn at $3\\times$ length for visibility) paired with a true $1:1$ scale zoomed merge view ($x \\in \[1300, 2500]\\text{ m}$).
* **Real-Time Analytics:**

  * **14 Summary Metrics:** Time, Demand, Cars on road, Mean speed, Downstream flow, Cars on ramp, Waiting to enter, Merges (forced), Crashes, Decel clips, Min gap, VKT, VHT, and Total System Delay ($\\text{veh}\\cdot\\text{h}$).
  * **Time–Space \& Shockwave Diagram:** 15-minute rolling windows highlighting congested fronts ($v < 35\\text{ km/h}$).
  * **Fundamental Diagrams:** Empirical 30 s $(k, q)$ samples plotted against both the analytical IDM equilibrium curve and a live ordinary-least-squares Greenshields fit ($q\_{\\text{cap}} = v\_f k\_j / 4$).
  * **Ramp Metering Diagnostics (Figures 1 \& 2):** Live tracking of Sensor 1 \& 2 occupancies against horizontal thresholds ($o\_{\\text{crit},1}$, $o\_{\\text{crit},2}$) and ramp queue length against storage capacity ($n\_{\\max}$).
  * **Sensor Audit \& Individual Vehicle Probe:** Ground-truth detector comparison and per-vehicle speed, gap, and acceleration traces.

\---

## Default Parameters \& Reproducing Experiments

### 1\. IDM Driver \& Vehicle Parameters

Each vehicle draws an **Aggressiveness Index** $\\text{agg} \\sim \\mathcal{N}\_{\[0.35, 0.65]}(0.50, 0.10^2)$ that inversely scales desired time gap $T$ and directly scales max acceleration $a$ (set $\\sigma = 0$ and click **Apply \& reset** for homogeneous drivers):

|Parameter|Symbol|Default ($\\mu \\pm \\sigma$, $\[\\min, \\max]$)|Units|
|-|-|-|-|
|Desired speed|$v\_0$|$120 \\pm 12$ ($\[96, 144]$)|$\\text{km/h}$|
|Desired time gap|$T$|$1.0 \\pm 0.3$ ($\[0.5, 1.6]$)|$\\text{s}$|
|Minimum jam gap|$s\_0$|$2.0 \\pm 0.45$ ($\[1.1, 2.9]$)|$\\text{m}$|
|Max acceleration|$a$|$1.0 \\pm 0.35$ ($\[0.3, 1.7]$)|$\\text{m/s}^2$|
|Comfortable deceleration|$b$|$1.5 \\pm 0.4$ ($\[0.7, 2.3]$)|$\\text{m/s}^2$|
|Acceleration exponent / Length|$\\delta$ / $l$|$4.0$ / $5.0$|– / $\\text{m}$|
|Ramp speed limit / Time step|$v\_{\\text{ramp}}$ / $\\Delta t$|$90$ / $1.0$|$\\text{km/h}$ / $\\text{s}$|

### 2\. Reproducing Baseline vs. ALINEA Trials

1. Enter a fixed integer in the **Seed** box (e.g., `123456`) so vehicle arrivals and driver attributes are identical across runs.
2. Set **Mainline demand** ($q\_{\\text{in}}$) and **On-ramp demand** ($q\_{\\text{ramp}}$) (e.g., $1800 + 600 = 2400\\text{ veh/h}$ total demand).
3. **Baseline (`Meter OFF`):** Leave *Dynamic ALINEA ramp meter* unchecked, click **Reset**, run to $t = 3600\\text{ s}$, and record **Delay** and **Projected Capacity**.
4. **ALINEA Control (`Meter ON`):** Check *Dynamic ALINEA ramp meter*, configure $o\_{\\text{crit},2}$ (default $22%$, recommended tuning $26%\\text{–}30%$), $o\_{\\text{crit},1}$ ($65%\\text{–}75%$), $n\_{\\max}$ ($57\\text{ veh}$), and base/max release rate ($600\\text{–}780\\text{ veh/h}$). Note that the first $900\\text{ s}$ ($15\\text{ min}$) is a fixed-rate sensor calibration phase before closed-loop ALINEA feedback engages.



