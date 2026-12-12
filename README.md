# MatLab_Proj_Repo

#MATLAB/Simulink Portfolio

BEng (Hons) Electrical and Electronics Engineering, University of Hertfordshire (First Class).
Embedded firmware, IoT and power electronics. Based in Wattala, Sri Lanka.



---

## Project 1: Solar PV System Modelling (MATLAB/Simulink)

Simulation study of PV cell behaviour, array configurations and a 100 kW grid-connected PV system with MPPT. Built with Simulink and Simscape Electrical, with MATLAB scripts to automate the parameter sweeps and plots.

> **What is mine and what is not:** The PV array blocks and test circuits (1a-1c) were built and swept by me. The 100 kW grid-connected model (1d) is based on MathWorks' *100-kW Grid-Connected PV Array (Detailed Model)* example, which I ran and analysed. My contribution there is the analysis: overlaying the P-V curve, comparing MPPT output with the true maximum power point, and the irradiance study.

### 1a. Effect of temperature and irradiance on a PV module

Swept cell temperature (20-40 °C, 1000 W/m²) and irradiance (800-1200 W/m², 25 °C), recording Voc and Isc automatically with a MATLAB script.

| Condition | Isc | Voc |
|---|---|---|
| 20 → 40 °C | 7.82 → 7.98 A (slight rise) | 36.95 → 34.33 V (clear fall) |
| 800 → 1200 W/m² | 6.29 → 9.42 A (almost linear) | 35.96 → 36.57 V (logarithmic, small change) |

**Takeaway:** Temperature mainly lowers voltage, so hot panels lose power. Irradiance mainly changes current, so power follows sunlight almost proportionally.

### 1b. I-V and P-V characteristics (single module)

Swept the load resistance with a script and plotted I-V and P-V curves. Maximum power among the tested loads: **212.9 W at 29.18 V, 7.30 A**.

### 1c. Series and parallel connection of four modules

| Configuration | Voc | Max power | Voltage at MPP | Current at MPP |
|---|---|---|---|---|
| 1 module | 36.3 V | 212.9 W | 29.2 V | 7.30 A |
| 4 in series | 145.2 V | 851.5 W | 116.7 V | 7.30 A |
| 4 in parallel | 36.3 V | 851.5 W | 29.2 V | 29.2 A |

**Takeaway:** Series connection multiplies voltage, parallel connection multiplies current, and both give about four times the power.

### 1d. Grid-connected 100 kW PV system with incremental conductance MPPT

System: PV array → boost converter (5 kHz, MPPT) → three-level voltage source converter → transformer → grid. The DC link is regulated at 600 V.

- DC link settled at **600.04 V** after the start-up transient.
- PV output **99.62 kW**; power delivered to the grid **98.01 kW** (about 98.4% of PV power).
- Overlaid the simulated P-V curve to compare the MPPT result with the curve's true maximum:

| Irradiance | Curve MPP | MPPT result | Tracking efficiency | PV current |
|---|---|---|---|---|
| 1000 W/m² | 100.7 kW @ 273 V | 99.62 kW @ 264 V | 98.9% | ~378 A |
| 600 W/m² | 60.1 kW @ 272 V | 59.80 kW @ 265.8 V | 99.5% | ~225 A |
| 120 W/m² | 11.43 kW @ 258 V | 11.41 kW @ 255 V | 99.8% | ~45 A |

**Takeaway:** As irradiance falls, power and current fall almost in proportion while the voltage barely moves. The MPPT holds the voltage near the maximum power point, and tracking efficiency stays near 99% because the P-V peak flattens at low irradiance.

Controller settings used: DC-bus regulator Kp = 7, Ki = 800; current regulator Kp = 0.3, Ki = 20; control sample time 100 µs.

**Methods compared:** Perturb and Observe (simple, but oscillates around the MPP and struggles with rapid irradiance changes) versus Incremental Conductance (dP/dV = I + V·dI/dV; better under changing irradiance, more computation).

**Tools:** MATLAB, Simulink, Simscape Electrical (Specialized Power Systems)

---

## Project 2: Single-phase Full-Bridge SPWM Inverter (Simulink)

Four-IGBT full-bridge inverter with sine-triangle PWM gating, RL load, and RMS, THD and FFT measurement.

- Screenshot / scope plot: `images/spwm_inverter.png`


---

## Other Work

- Embedded firmware: C/C++, FreeRTOS, ESP32/STM32, MQTT, BLE
- IoT and wireless: LoRaWAN field deployment, Wi-SUN mesh networking
- Hardware: custom CAN USB converter board (STM32F103, TJA1050), test jigs and Python flashing automation

---

## Repository Layout

```
/pv-system/
  models/     .slx files (note MATLAB version and required toolboxes)
  scripts/    MATLAB sweep and plotting scripts
  results/    figures
/spwm-inverter/
```

Requires MATLAB with Simulink and Simscape Electrical.            
