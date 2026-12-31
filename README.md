# Formula Student EV — Safety and Telemetry Board Schematics

Schematics (PDF) of low-voltage electronics boards designed in **KiCad** for our
Formula Bharat electric race car (Velocita E-Racing, PSG iTech, car E18).
Only the schematics are shared here; PCB layouts and fabrication files are not included.

| Board | What it does | Main parts |
|---|---|---|
| [TSAL + SCS Board](schematics/FB_TSAL_SCS.pdf) | Drives the Tractive System Active Light and checks the safety-critical signals (SCS) for open/short faults | Window comparators (LM311), CD4049/CD4081 logic, 555 timers for flashing and viability, MOSFET lamp drivers |
| [AIR SCS Board](schematics/FB_AIR_SCS_Board.pdf) | Monitors accumulator isolation relay (AIR) and HV-present signals; latches IMD/AMS faults | Isolated supply for the HV side, HV detection, CD4043 latches, CD4069/4071/4070/4081 logic, relay output stages |
| [Charging Shutdown](schematics/FB_Charging_Shutdown.pdf) | Shutdown circuit for the charging handcart: opens the loop on IMD or AMS faults or the shutdown button | Three 12 V relay power stages (IMD, AMS, charging shutdown), reset switches, discharge control, Micro MATE-N-LOK harness connectors |
| [Telemetry Board](schematics/FB_Telemetry_Board.pdf) | Collects and displays car data | Arduino UNO R4 WiFi, UART link to the accumulator, SPI link to the APPS board, pressure and current sensors, 4.0" TFT, USB for AMS data |

Design notes:
- Safety paths use discrete comparators and CMOS logic (no microcontroller), so they keep
  working even if any MCU fails.
- Designed to the Formula Bharat 2027 rulebook (v1.2).

## Author
Adithyaa J — Electrical Lead, Velocita E-Racing (Formula Bharat), PSG iTech
