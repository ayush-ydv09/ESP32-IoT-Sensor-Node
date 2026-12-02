# Changelog — ESP32 IoT Sensor Monitoring & Alerting System

## Rev 1.1 (Audit & Improvement Release)
### 1. AO3401A Reverse-Polarity Protection (`Q2`) Audit & Gate Resistor Addition (`R15`)
- **Original Audit Question:** Reviewed whether `Q2` (AO3401A P-MOSFET, SOT-23: `1=G`, `2=S`, `3=D`) should have Source on `+5V_FUSED` and Drain on `+5V_EXT`.
- **Engineering Reasoning:** In a P-channel MOSFET, the intrinsic body diode points from **Drain (Anode) to Source (Cathode)**.
  - Keeping **Drain (`Pin 3`) = `+5V_FUSED` (input)** and **Source (`Pin 2`) = `+5V_EXT` (output)** is **electrically required** for reverse-polarity blocking: under normal `+5V` input, the body diode initially pulls Source to `~4.3V`, making `V_GS = -4.3V < V_GS(th)` and turning the channel ON (`R_DS(on) ~ 50 mOhm`, `dV ~ 26 mV`); under reverse `-5V` input, the body diode is reverse-biased and `V_GS = 0V`, completely blocking reverse current.
  - Swapping Source and Drain would forward-bias the body diode during reverse polarity and destroy the downstream sensors.
- **Improvement Implemented:** Added **`R15` (10 kΩ, 0805)** between `Q2` Gate (`Pin 1`, net `PMOS_GATE`) and `GND` as a gate pull-down to GND. Because AO3401A `V_GS(max) = ±12V` and the input is regulated `5.0V` (`5.25V` max), a gate-source Zener clamp is not required for regulated 5 V operation (documented as optional if unregulated >12 V supplies are ever used).
- **Updated Files:** `ESP32_IoT_Sensor_Node.kicad_sch`, `ESP32_IoT_Sensor_Node.kicad_pcb`, `ESP32_IoT_Sensor_Node.net`, `BOM.csv`, `Design_Calculations.md`, `Assumptions_and_Risks.md`.

### 2. Full Subsystem Audits (Preserved & Documented)
- **MQ Analog Channels (`MQ-135/GPIO35`, `MQ-4/GPIO34`, `MQ-3/GPIO32`):** Verified `10k/10k/1k/100nF` (`K=0.5`, `V_ADC=2.500V @ 5.0V / 2.625V @ 5.25V`, `R_th=6kΩ`, `f_c=265.26 Hz`, `P_R=0.625 mW`). Kept provisional pending bench confirmation of `V_AO_max` and kept `DO` pins NC.
- **External 5V Power Budget:** Verified `520 mA` steady-state / `~728 mA` cold-heater inrush, `J3` (13.5 A rated), `F1` (1.1 A hold / 2.2 A trip), `Q2` (`13.52 mW`), and `0.85 mm` main bus vs `0.343 mm` IPC-2221 minimum. Kept `J1` Pin 15 (`VIN`) NC.
- **Buzzer Driver (`Q1`, `R10`, `R11`, `D2`):** Verified `MMBT2222A` SOT-23 pinout (`1=B`, `2=E`, `3=C`), `I_B_net = 2.53 mA`, `D2` flyback polarity (`K` to `+5V_EXT`, `A` to `BUZZER_NEG`), and electromagnetic vs. piezoelectric distinction.
- **ESP32 & Sensor Connectors:** Preserved all 9 GPIO mappings, 25.40 mm `J1/J2` spacing (with 22.86 mm clone warning), `ESP32_ANTENNA_KEEPOUT`, exact `DHT22` (`1=+, 2=OUT, 3=-`) and `OLED` (`1=GND, 2=VDD, 3=SCK, 4=SDA`) pin orders, and function-labelled `MQ` headers.

### 3. Verification Status
- **Completed:** Python S-expression syntax balance, netlist-to-PCB synchronization check, and geometric pre-check.
- **Pending (Local KiCad 8 Required):** Native KiCad ERC, native KiCad DRC, `B.Cu` zone fill (`B`), 3D inspection, and Gerber/Excellon export.

## Rev 1.1-3D (3D Model Assignments)
- Added portable `${KICAD8_3DMODEL_DIR}` 3D model references (`.wrl`) to all **40** electrical footprints in `ESP32_IoT_Sensor_Node.kicad_pcb` (`R1–R15`, `C1–C10`, `F1`, `Q1`, `Q2`, `D2`, `D3`, `D4`, `BZ1`, `J1–J8`).
- Preserved all footprint positions, rotations, nets, tracks, vias, zones, schematic, and reference designators unchanged.
- **Unassigned / Unavailable Models:**
  - `H1–H4` (`MountingHole_3.2mm_M3`): Mechanical holes (no 3D body).
  - **ESP32 DevKit V1 (30-pin daughterboard):** Not included in KiCad 8's standard `${KICAD8_3DMODEL_DIR}` library; `J1` and `J2` female headers have `PinSocket_1x15_P2.54mm_Vertical.wrl` assigned.
- **Verification Status:** KiCad 8 is not installed in this environment; 3D Viewer rendering must be visually confirmed locally (`Alt+3` in KiCad 8 PCB Editor).
