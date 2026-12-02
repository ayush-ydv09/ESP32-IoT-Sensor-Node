# ESP32 IoT Sensor Monitoring & Alerting System (KiCad 8 Carrier PCB)

## Project Contents
- `ESP32_IoT_Sensor_Node.kicad_pro` — KiCad 8 project & design rules (Default, Power_5V, Power_3V3 netclasses)
- `ESP32_IoT_Sensor_Node.kicad_sch` — Native KiCad 8 schematic (9 logical sections, embedded symbols, wires, labels, power flags, NC markers)
- `ESP32_IoT_Sensor_Node.kicad_pcb` — Native KiCad 8 2-layer PCB (100x80mm, 43 footprints, routed F.Cu/B.Cu tracks, GND pour zone, ESP32 antenna keepout)
- `ESP32_IoT_Sensor_Node.net` — KiCad S-expression netlist
- `BOM.csv` — Complete Bill of Materials
- `Design_Calculations.md` — ADC divider/filter, power budget, PMOS, LED/buzzer, and IPC-2221 calculations
- `Assembly_Notes.md` — Step-by-step assembly & safe bring-up procedure
- `Assumptions_and_Risks.md` — Unresolved hardware risks requiring confirmation prior to fab

## Required Local KiCad 8 Verification Steps (Stages 5 & 6)
Because `kicad-cli` is not installed in the automated generation environment, run the following commands locally in KiCad 8 before fabrication:

```bash
# 1. Open project in KiCad 8 GUI to visually inspect schematic & PCB, and press 'B' in PCB Editor to fill the B.Cu GND copper zone.

# 2. Run native Schematic ERC
kicad-cli sch erc --output erc_report.rpt ESP32_IoT_Sensor_Node.kicad_sch

# 3. Run native PCB DRC (after filling zones with 'B' and saving in PCB Editor)
kicad-cli pcb drc --output drc_report.rpt ESP32_IoT_Sensor_Node.kicad_pcb

# 4. Export Gerbers & Excellon Drill files
mkdir -p fab/gerbers
kicad-cli pcb export gerbers --output fab/gerbers/ ESP32_IoT_Sensor_Node.kicad_pcb
kicad-cli pcb export drill --output fab/gerbers/ ESP32_IoT_Sensor_Node.kicad_pcb

# 5. Render 3D Board View
kicad-cli pcb render --output board_3d_top.png --side top ESP32_IoT_Sensor_Node.kicad_pcb
kicad-cli pcb render --output board_3d_bottom.png --side bottom ESP32_IoT_Sensor_Node.kicad_pcb
```
