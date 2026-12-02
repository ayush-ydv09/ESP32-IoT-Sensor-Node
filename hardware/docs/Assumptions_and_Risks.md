# Design Assumptions & Unresolved Risks (MANDATORY PRE-FABRICATION CHECKLIST)

1. **UNCONFIRMED MQ Sensor Module Pinout (HIGH RISK):**
   - Visible labels on the modules include `AO`, `DO`, and `GND`; the 4th pin is assumed `VCC`, but the exact physical 1-to-4 ordering varies across MQ breakout vendors (some are `VCC-GND-DO-AO`, others are `AO-DO-GND-VCC`).
   - Connectors `J6`, `J7`, `J8` are function-labelled (`VCC_TBC`, `GND_TBC`, `DO_NC`, `AO_TBC`). **Do NOT plug MQ modules directly into `J6`–`J8` without verifying physical pin order with a multimeter/visual check first**, or connect via 4-pin jumper harnesses.
2. **UNCONFIRMED MQ Maximum Analog Output Voltage (`V_AO_max`):**
   - The provisional 10kΩ / 10kΩ divider yields 2.50V at 5.0V and 2.625V at 5.25V. Verify on the bench under high gas concentration that `AO` never exceeds the 5V supply rail before mating the ESP32.
3. **ESP32 DevKit V1 30-Pin Row Spacing (CRITICAL MECHANICAL CHECK):**
   - `J1` and `J2` are spaced at **25.40 mm (1.000 inch / 1000 mil)**, standard for the DOIT ESP32 DevKit V1 30-pin board. Some 30-pin clones use **22.86 mm (0.900 inch / 900 mil)**. Measure your exact DevKit with calipers before ordering the PCB.
4. **External 5V vs USB Power Isolation:**
   - `J1` Pin 15 (`VIN`) is intentionally unconnected so external 5V cannot back-feed the PC USB port. Both power domains share a common `GND`.
5. **Buzzer Type & Flyback Diode (`D2`):**
   - Populate `D2` (`1N4148W`) for electromagnetic (coil) buzzers; omit (DNP) for piezoelectric buzzers.
6. **Stages 5 & 6 Local KiCad Verification Required:**
   - KiCad (`kicad-cli` / GUI) was not available in the generation environment. Native KiCad ERC, KiCad DRC, zone fill verification, Gerber/Drill export, and 3D inspection **must** be executed locally in KiCad 8 before sending to fabrication.
