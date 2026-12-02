# Assembly & Bring-Up Notes

1. **Soldering Order:**
   - Solder SMD passives (`R1–R13`, `C1, C3–C10`, `F1`) and SMD semiconductors (`Q1`, `Q2`, `D2` if electromagnetic buzzer) first.
   - Leave `R14` unpopulated (DNP) if your DHT22 breakout module already has an onboard pull-up resistor.
   - Solder THT components next: `C2` (observe polarity!), `D3` (Green LED, flat side = Pin 1 Cathode), `D4` (Red LED), `BZ1` (observe `+` Pin 1), `J3` (5.08mm terminal), `J4`, `J5`, `J6–J8`, and finally `J1`/`J2` (insert an unpowered ESP32 DevKit or spacer jig while tack-soldering `J1`/`J2` to guarantee parallel alignment).
2. **Power-On Bring-Up (WITHOUT ESP32 or Modules Installed):**
   - Apply regulated 5.0V to `J3` (Pin 1 = `+5V`, Pin 2 = `GND`).
   - Measure `+5V_EXT` across `C2`: expect `4.95V–5.00V`.
   - Test reverse-polarity protection briefly with a current-limited bench supply: `+5V_EXT` must remain `0V`.
   - Confirm `J1` Pin 15 (`VIN`) reads `0V` (isolated).
3. **Sensor Conditioning Verification (WITH MQ Modules, WITHOUT ESP32):**
   - Verify MQ module physical pin order before connecting to `J6`, `J7`, `J8`.
   - Power external 5V, allow 2–3 minutes warm-up, and measure `J1` Pins 4 (`D34`), 5 (`D35`), and 6 (`D32`) with a multimeter. Confirm all three voltages are **strictly <= 2.65V** before inserting the ESP32 DevKit!
4. **Final Integration:**
   - Disconnect power, seat ESP32 DevKit V1 into `J1`/`J2` with **antenna at the TOP** (over `ESP32 ANTENNA KEEPOUT`) and **USB port at the BOTTOM**.
   - Connect USB to ESP32 and external 5V to `J3`.
