# Design Calculations — ESP32 IoT Sensor Monitoring & Alerting System

## 1. Analog Input Conditioning (MQ-135, MQ-4, MQ-3)
Each channel uses a 10kΩ / 10kΩ 1% voltage divider followed by a 1kΩ series protection/RC filter resistor and 100nF X7R filter capacitor (`R_top=10k`, `R_bot=10k`, `R_ser=1k`, `C_flt=100nF`).

- **Divider Ratio:**
  $$K = \frac{R_{bot}}{R_{top} + R_{bot}} = \frac{10\,\text{k}\Omega}{10\,\text{k}\Omega + 10\,\text{k}\Omega} = 0.500$$
- **Maximum ADC Input Voltage (Provisional, pending bench check of $V_{AO,\max}$):**
  - At $V_{AO} = 5.00\,\text{V}$: $V_{ADC} = 2.500\,\text{V}$
  - At $V_{AO} = 5.25\,\text{V}$ (+5% rail tolerance): $V_{ADC,\max} = 2.625\,\text{V}$
  - Safely below ESP32 absolute maximum ($3.3\,\text{V}$) and within ESP32 ADC1 11 dB attenuation usable range.
- **Resistor Power Dissipation:**
  - At $V_{AO} = 5.00\,\text{V}$: $I = 5.00 / 20\,\text{k}\Omega = 0.250\,\text{mA} \implies P = I^2 R = 0.625\,\text{mW}$ per resistor.
  - At $V_{AO} = 5.25\,\text{V}$: $P = 0.689\,\text{mW}$ per resistor (~180x margin on 0805 125mW rating).
- **RC Low-Pass Filter Cutoff Frequency:**
  - Thevenin source resistance: $R_{th} = (R_{top} \parallel R_{bot}) + R_{ser} = 5\,\text{k}\Omega + 1\,\text{k}\Omega = 6.0\,\text{k}\Omega$
  - Cutoff frequency: $f_c = \frac{1}{2\pi R_{th} C_{flt}} = \frac{1}{2\pi (6000)(100 \times 10^{-9})} = 265.26\,\text{Hz}$
  - Source impedance ($6\,\text{k}\Omega$) is well below the 10kΩ guideline for ESP32 SAR ADC sampling accuracy.

## 2. External 5V Power Budget & Protection
The ESP32 DevKit is powered independently via USB. External regulated 5V (`J3`) feeds the three MQ modules and the buzzer with a common `GND` reference. `J1` Pin 15 (`VIN`) is intentionally left unconnected.

| Load | Nominal Current @ 5V | Notes |
|---|---|---|
| MQ-135 Module | 170 mA | Heater <= 800 mW (~160 mA) + onboard LED/LM393 (~10 mA) |
| MQ-4 Module | 160 mA | Heater <= 750 mW (~150 mA) + onboard LED/LM393 (~10 mA) |
| MQ-3 Module | 160 mA | Heater <= 750 mW (~150 mA) + onboard LED/LM393 (~10 mA) |
| 5V Active Buzzer (`BZ1`) | 30 mA | Intermittent alert load |
| **Total Steady-State** | **520 mA** | |
| **Cold-Heater Inrush (~1.4x)** | **~728 mA** | Recommend regulated **5V / 2A** external PSU |

- **Input Fuse (`F1`):** 1206 PTC resettable fuse, $I_{hold} = 1.1\,\text{A}$, $I_{trip} = 2.2\,\text{A}$.
- **Reverse-Polarity Protection (`Q2`, AO3401A P-MOSFET):**
  - Why PMOS instead of a Schottky diode? MQ gas sensor heaters require $5.0\,\text{V} \pm 0.1\,\text{V}$ to $\pm 0.2\,\text{V}$ for stable sensitivity. A Schottky diode drops $0.35\text{–}0.5\,\text{V}$ (reducing heater voltage to ~4.5V).
  - AO3401A has $R_{DS(on)} \le 50\,\text{m}\Omega$ at $V_{GS} = -4.5\,\text{V}$:
  - Voltage drop at 520 mA: $\Delta V = 0.52 \times 0.05 = 26.0\,\text{mV}$ ($V_{out} \approx 4.974\,\text{V}$).
  - Power dissipation: $P = 0.52^2 \times 0.05 = 13.52\,\text{mW}$.
- **IPC-2221 External Copper Trace Width (1 oz Cu, $\Delta T = 10^\circ\text{C}$):**
  - At $I = 1.1\,\text{A}$ (PTC hold rating): minimum width = $0.343\,\text{mm}$.
  - Routed width on PCB: **$0.85\,\text{mm}$** main bus (`+5V_IN`, `+5V_FUSED`, `+5V_EXT`), **$0.65\,\text{mm}$** module taps (~2.5x safety margin).

## 3. 3.3V Carrier Load (Supplied by ESP32 DevKit USB LDO)
- DHT22 (`J4`): ~2.5 mA max during conversion
- SSD1306 0.96" OLED (`J5`): ~25 mA max (all pixels lit)
- Green LED (`D3`, $V_F \approx 2.1\,\text{V}$, $R_{12}=220\,\Omega$): $I = (3.3 - 2.1)/220 = 5.45\,\text{mA}$
- Red LED (`D4`, $V_F \approx 1.9\,\text{V}$, $R_{13}=270\,\Omega$): $I = (3.3 - 1.9)/270 = 5.19\,\text{mA}$
- Buzzer BJT Base (`Q1`, $R_{10}=1\,\text{k}\Omega$): $I_B = (3.3 - 0.7)/1000 = 2.60\,\text{mA}$
- **Total 3.3V carrier load:** **40.74 mA** (well within DevKit LDO margin and ESP32 per-GPIO 12mA recommended limit).

## 4. Buzzer Driver (`Q1`, MMBT2222A)
- $I_B \approx 2.60\,\text{mA}$ (minus $0.07\,\text{mA}$ through $R_{11}=10\,\text{k}\Omega$ pulldown $\implies 2.53\,\text{mA}$ net base current).
- At forced $\beta = 15$, supports $I_C \approx 38\,\text{mA}$ in hard saturation ($V_{CE(sat)} < 0.2\,\text{V}$), easily driving a 20–30 mA 5V buzzer.
- `R11` (10kΩ) pulls the base to GND during ESP32 boot/reset so the buzzer does not chirp while GPIO25 is high-Z.
- `D2` (1N4148W): populate if using an **electromagnetic** buzzer; leave DNP if using a **piezoelectric** buzzer.

## 5. Rev 1.1 Audit Notes
- **Q2 (AO3401A) Topology:** Drain (Pin 3) = `+5V_FUSED`, Source (Pin 2) = `+5V_EXT`, Gate (Pin 1) = `PMOS_GATE` via `R15` (10 kΩ) to `GND`. Body diode (`D ->|-- S`) blocks reverse polarity while normal polarity turns the channel ON (`V_GS = -4.974V`, well within `±12V` `V_GS(max)`).
- **Connector Rating:** `J3` (Phoenix MKDS 1,5/2-5,08) is rated to 13.5 A, providing >18x margin over peak inrush.
