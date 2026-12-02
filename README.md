# ESP32 IoT Sensor Node

A KiCad-based hardware design project for an ESP32 multi-sensor IoT node. It brings together sensor interfaces, power-input circuitry, signal-conditioning networks, indicator outputs, and a two-layer PCB layout.

> **Project status:** Design portfolio project. This repository does not claim that the PCB has been fabricated, electrically validated, or field-tested.

## Repository structure

```text
ESP32-IoT-Sensor-Node/
├── README.md
├── .gitignore
├── hardware/
│   ├── KiCad/
│   │   ├── ESP32_IoT_Sensor_Node.kicad_pro
│   │   ├── ESP32_IoT_Sensor_Node.kicad_sch
│   │   ├── ESP32_IoT_Sensor_Node.kicad_pcb
│   │   ├── ESP32_IoT_Sensor_Node.net
│   │   └── BOM.csv
│   └── docs/
│       ├── Assembly_Notes.md
│       ├── Assumptions_and_Risks.md
│       ├── CHANGELOG.md
│       └── Design_Calculations.md
├── docs/
│   └── KiCad_Project_Original_README.md
└── images/
    └── README.md
```

## Open the design

1. Install KiCad 8 or a compatible newer version.
2. Open `hardware/KiCad/ESP32_IoT_Sensor_Node.kicad_pro`.
3. Open the schematic or PCB editor from the project manager.
4. To inspect the board in 3D, open the PCB editor and select **View → 3D Viewer**.

### 3D model support

The PCB file contains **40 3D model references**. Many use KiCad's `${KICAD8_3DMODEL_DIR}` library path. The matching KiCad 3D model libraries must be installed for those models to render. The presence of model references does not by itself confirm that every component has a matching model or that every model is perfectly aligned.

## Design documentation

- [Design calculations](hardware/docs/Design_Calculations.md)
- [Assumptions and risks](hardware/docs/Assumptions_and_Risks.md)
- [Assembly notes](hardware/docs/Assembly_Notes.md)
- [Change log](hardware/docs/CHANGELOG.md)

Read the assumptions and risks before interpreting the design as hardware-ready. Sensor-module pinouts, analog-output limits, and the exact ESP32 DevKit variant are documented as assumptions requiring confirmation.

## Verification status

The repository contains native KiCad source files and supporting design notes. Native KiCad ERC and DRC reports are not included as verified reports. A routed PCB and 3D model references are not proof of electrical, mechanical, or manufacturing validation.

## Screenshots

The repository includes the following screenshots captured from the current project:
- `images/schematic.png` — schematic overview
- `images/pcb-layout.png` — routed PCB layout
- `images/pcb-3d-top.png` — 3D top view
- `images/pcb-3d-angle.png` — 3D angled view

**3D-view limitation:** the current 3D screenshots show the carrier PCB and its assigned component models, but do not include a 3D model of the ESP32 DevKit daughterboard. The two socket rows are visible instead. This is documented in the Rev 1.1-3D changelog.

## Tools

- KiCad 8
- KiCad schematic editor and PCB editor
- KiCad 3D Viewer

## License

No license has been selected. Add a `LICENSE` file before indicating that others may reuse or modify this design.
