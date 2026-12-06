# Educational Z80 Single Board Computer (EduSBC) — Components

> **Revision:** 1.4  
> **Date:** 2026-12-02  
> **Target PCB:** Standard Eurocard (160.0 mm × 100.0 mm), 2-Layer, 1.6 mm thickness, Green Soldermask, White Silkscreen  
> **EDA Tool:** KiCad 9 (Debian Linux 13 amd64)  
> **Repository:** https://github.com/lynchaj/edu_sbc  
> **Distributor Part Numbers:** DigiKey / Mouser / Newark

---

## 1. Summary by Component Category (Labs 1–9)

| Category | Total Quantity | Notes |
| :--- | :---: | :--- |
| **Integrated Circuits (Active DIP)** | 11 | Z80 CPU, 82C55 PPI, 16C550 UART, 28C256 EEPROM, AS6C62256 SRAM, 74HCT138, 74HCT139, 74HCT14, **74HCT273 (`U12`)**, **2× 74HCT32 (`U13`, `U14`)** |
| **Interface & Transceiver ICs** | 2 | MAX232N RS-232 Transceiver (`U11`), DS1813-5+ Reset Supervisor (`U2`) |
| **Transistors** | 1 | **2N3904 NPN TO-92 (`Q1`: `~{BUSREQ}` Open-Collector Inverter)** |
| **Voltage Regulator & Thermal** | 2 | LM7805 TO-220 +5V Regulator (`U1`) + Aavid Stamped Heatsink (`HS1`) |
| **Canned TTL Oscillators** | 2 | 4.0000 MHz (`X1`) and 1.8432 MHz (`X2`) in DIP-8 packages |
| **DIP IC Sockets (100% Socketed)** | **14** | 3× DIP-40 (`U4, U9, U10`), 2× DIP-28 (`U7, U8`), **1× DIP-20 (`U12`)**, 3× DIP-16 (`U5, U6, U11`), **3× DIP-14 (`U3, U13, U14`)**, 2× DIP-8 (`X1, X2`) |
| **Connectors & Headers (All Horizontal)** | 5 | 5.5×2.1 mm DC Barrel Jack (`J1`), 26-pin Box Header (`J2`), DE-9 Male R/A (`J3`), 6-pin TTL R/A (`J4`), **50-pin Hooded Box Header (`J5`)** |
| **Switches** | 2 | SPDT Power Slide Switch 4A (`SW1`, custom footprint), 6 mm Tactile Reset Pushbutton (`SW2`) |
| **Jumpers & Shunts** | 4 | 3× 3-pin Jumpers (`JP1`–`JP3`: ROM Type, ROM WP, GPIO Power) + 1× 2-pin Jumper (`JP4`: Interrupt Enable) + 4× Shunts |
| **Diodes & LEDs** | 8 | 4× 1N5819 Schottky (`D1`, `D4`, `D5`, `D6`), 1N4001 Silicon Diode (`D2`), 3.0 mm Green Power LED (`D3`), 3.0 mm Red UART Status LED (`D7`), 3.0 mm Red HALT LED (`D8`) |
| **Resistors & Arrays** | 9 | 1× 10kΩ×5 Bussed SIP-6 Network (`RN1`, pins 4–5 NC), 6× 1.0kΩ 1/4W Axial (`R1`–`R3`, `R6`–`R8`), 2× 10kΩ 1/4W Axial (`R4`, `R5`) |
| **Capacitors** | 25 | 2× Electrolytic Bulk (`C1`: 220µF, `C4`: 47µF) + 23× Ceramic 50V (`C3`: 1× 0.33µF; `C18–C21`: 4× 1.0µF; `C2, C5–C17, C22–C24`: 17× 100nF; `C25`: 1× 100pF) |
| **Test Point Loops** | 13 | Keystone Miniature Through-Hole Test Point Loops (`TP1`–`TP13`) |
| **Mechanical & Mounting Hardware** | 4 | 4× M3 × 10 mm Brass Standoffs + Screws + Rubber Feet (`H1`–`H4`) |
| **External Lab Accessories** | 3 | Qualtek `QAWA-24-12-US01` 12V 2A Adapter, DTECH `DT-9008` FT232RL TTL Cable, DTECH `DT-5002B` USB-DE-9 Female Cable *(Schematic/PCB Notes only)* |

---

## 2. KiCad 9 Library Audit & Exceptions
- **100% Built-in KiCad Symbols:** Every schematic symbol (including `U12` `74xx:74LS273`, `U13`/`U14` `74xx:74LS32`, `J3` `Connector:DE9_Pins`, `J5` `Connector_Generic:Conn_02x25_Odd_Even`) uses standard built-in KiCad 9 libraries.
- **Footprint Exception Flagged:** Only `SW1` uses a project-local footprint (`edu_sbc:SW_Slide_Power_SPDT`) for 4.70 mm 4A terminal spacing, 1.30 mm drills, and external `ON`/`OFF` silkscreen legends.

---

## 3. Detailed Bill of Materials (Labs 1–9)

| Item | Ref Des | Qty | Value | Description | KiCad Symbol | KiCad Footprint | Library Audit | Manufacturer | MPN | DigiKey | Mouser | Newark | Datasheet |
| :---: | :--- | :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `J1` | 1 | 5.5 × 2.1 mm | DC Power Barrel Jack, Center-Positive, Horizontal THT | `Connector:Barrel_Jack_Switch` | `Connector_BarrelJack:BarrelJack_Horizontal` | Built-in KiCad 9 | CUI Devices | PJ-102AH | CP-102AH-ND | 490-PJ-102AH | 16M4548 | Datasheets/CUI_PJ-102AH.pdf |
| 2 | `SW1` | 1 | SPDT 4A 28V | Power Slide Switch, SPDT, 4.70 mm Pitch, 4A @ 28VDC | `Switch:SW_SPDT` | `edu_sbc:SW_Slide_Power_SPDT` | Custom Exception | C&K / Littelfuse | V80212S205QE | CKN9127-ND | 611-V80212S205QE | 97K2284 | — |
| 3 | `D1, D4, D5, D6` | 4 | 1N5819 | Schottky Barrier Diode, 40V 1A (Reverse Polarity `D1`, `U6 /G2B` Wired-OR `D4, D5`, UART Self-Reset `D6`) | `Diode:1N5819` | `Diode_THT:D_DO-41_SOD81_P10.16mm_Horizontal` | Built-in KiCad 9 | Vishay | 1N5819-E3/54 | 1N5819-E3/54GI-ND | 625-1N5819-E3/54 | 57AC8766 | Datasheets/Vishay_1N5819.pdf |
| 4 | `C1` | 1 | 220 µF 25V | Aluminum Electrolytic Bulk Input Capacitor, Low ESR, Radial | `Device:C_Polarized` | `Capacitor_THT:CP_Radial_D8.0mm_P3.50mm` | Built-in KiCad 9 | Nichicon | UVR1E221MED | 493-1082-ND | 647-UVR1E221MED | 48AC4862 | — |
| 5 | `C2, C5` | 2 | 100 nF 50V | Monolithic Ceramic Regulator Input/Output Bypass Capacitors, X7R | `Device:C` | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P5.00mm` | Built-in KiCad 9 | KEMET | C320C104K5R5TA | 399-4467-1-ND | 80-C320C104K5R | 89K8172 | — |
| 6 | `U1` | 1 | LM7805 | Linear Voltage Regulator +5V 1.5A, TO-220 Horizontal (Top-Left Zone) | `Regulator_Linear:LM7805_TO220` | `Package_TO_SOT_THT:TO-220-3_Horizontal_TabDown` | Built-in KiCad 9 | STMicroelectronics | L7805CV | 497-1443-5-ND | 511-L7805CV | 89K1171 | Datasheets/ST_L78_Series_Voltage_Regulators.pdf |
| 7 | `HS1` | 1 | TO-220 Heatsink | Stamped Aluminum Heatsink, Horizontal Bolt-On, Thermal Resist 13.2°C/W | `Mechanical:Heatsink` | `Heatsink:Heatsink_AAVID_TV5G_TO220_Horizontal` | Built-in KiCad 9 | Aavid / Boyd | 577202B00000G | 577202B00000G-ND | 532-577202B00G | 34M6519 | Datasheets/Aavid_Boyd_5770_TO220_Heatsink.pdf |
| 8 | `C3` | 1 | 0.33 µF 50V | Monolithic Ceramic Regulator Input Stability Cap, 5.0 mm Pitch | `Device:C` | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P5.00mm` | Built-in KiCad 9 | KEMET | C320C334K5R5TA | 399-4482-1-ND | 80-C320C334K5R | 89K8178 | — |
| 9 | `C4` | 1 | 47 µF 16V | Aluminum Electrolytic Output Bulk Capacitor, Radial | `Device:C_Polarized` | `Capacitor_THT:CP_Radial_D6.3mm_P2.50mm` | Built-in KiCad 9 | Nichicon | UVR1C470MDD | 493-1051-ND | 647-UVR1C470MDD | 74R3966 | — |
| 10 | `D2` | 1 | 1N4001 | Silicon Rectifier Diode 50V 1A (Regulator Reverse Discharge) | `Diode:1N4001` | `Diode_THT:D_DO-41_SOD81_P10.16mm_Horizontal` | Built-in KiCad 9 | Vishay | 1N4001-E3/54 | 1N4001-E3/54GI-ND | 625-1N4001-E3 | 57AC8749 | Datasheets/Vishay_1N4001.pdf |
| 11 | `R1` | 1 | 1.0 kΩ | Metal Film Resistor 1/4W 1% Axial (Power LED Limiter) | `Device:R` | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` | Built-in KiCad 9 | Yageo | MFR-25FTE52-1K | 1.0KXBK-ND | 603-MFR-25FTE52-1K | 38K0344 | — |
| 12 | `D3` | 1 | Green LED 3mm | 3.0 mm (T-1) Through-Hole Green Diffused Power LED | `Device:LED` | `LED_THT:LED_D3.0mm` | Built-in KiCad 9 | Kingbright | WP7104GD | 754-1264-ND | 604-WP7104GD | 83K4724 | Datasheets/Kingbright_WP7104GD_Green_LED.pdf |
| 13 | `U2` | 1 | DS1813-5+ | 5V Voltage Reset Supervisor with Pushbutton Debounce, Active-Low | `Power_Supervisor:MCP100-460D` | `Package_TO_SOT_THT:TO-92_Inline` | Built-in KiCad 9 | Analog Devices / Maxim | DS1813-5+ | DS1813-5+-ND | 700-DS1813-5 | 33C8403 | Datasheets/Dallas_Maxim_DS1813_Reset_Supervisor.pdf |
| 14 | `SW2` | 1 | B3F-1000 | 6.0 mm × 6.0 mm Momentary Tactile Pushbutton Switch | `Switch:SW_Push` | `Button_Switch_THT:SW_PUSH_6mm_H5mm` | Built-in KiCad 9 | Omron | B3F-1000 | SW400-ND | 653-B3F-1000 | 36K8703 | Datasheets/Omron_B3F_Tactile_Switch.pdf |
| 15 | `U3` | 1 | SN74HCT14N | Hex Schmitt Trigger Inverter, TTL Inputs | `74xx:74HC14` | `Package_DIP:DIP-14_W7.62mm` | Built-in KiCad 9 | Texas Instruments | SN74HCT14N | 296-1600-5-ND | 595-SN74HCT14N | 08F9083 | Datasheets/TI_SN74HCT14.pdf |
| 16 | `SKT_U3` | 1 | DIP-14 Socket | 14-Pin DIP IC Socket, Dual-Leaf Contacts, 7.62 mm Spacing | `Mechanical / Socket (Combined w/ U3)` | `Package_DIP:DIP-14_W7.62mm` | Built-in KiCad 9 | TE Connectivity | 1-2199298-2 | A100188-ND | 571-1-2199298-2 | 16M4542 | — |
| 17 | `X1` | 1 | 4.0000 MHz | Canned TTL Crystal Oscillator, 5V, DIP-8 | `Oscillator:CXO_DIP8` | `Oscillator:Oscillator_DIP-8` | Built-in KiCad 9 | ECS Inc. | ECS-2100AX-040 | XC1088-ND | 520-2100AX-040 | 41K2842 | Datasheets/ECS_2100_Oscillator.pdf |
| 18 | `SKT_X1` | 1 | DIP-8 Socket | 8-Pin DIP Socket for Oscillator X1 | `Mechanical / Socket (Combined w/ X1)` | `Package_DIP:DIP-8_W7.62mm` | Built-in KiCad 9 | TE Connectivity | 1-2199298-1 | A100187-ND | 571-1-2199298-1 | 16M4541 | — |
| 19 | `X2` | 1 | 1.8432 MHz | Canned TTL Crystal Oscillator, 5V, DIP-8 (Baud Clock) | `Oscillator:CXO_DIP8` | `Oscillator:Oscillator_DIP-8` | Built-in KiCad 9 | ECS Inc. | ECS-2100AX-018 | XC1086-ND | 520-2100AX-018 | 41K2841 | Datasheets/ECS_2100_Oscillator.pdf |
| 20 | `SKT_X2` | 1 | DIP-8 Socket | 8-Pin DIP Socket for Oscillator X2 | `Mechanical / Socket (Combined w/ X2)` | `Package_DIP:DIP-8_W7.62mm` | Built-in KiCad 9 | TE Connectivity | 1-2199298-1 | A100187-ND | 571-1-2199298-1 | 16M4541 | — |
| 21 | `C6–C9` | 4 | 100 nF 50V | Ceramic Bypass Caps for U2, U3, X1, X2 | `Device:C` | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P5.00mm` | Built-in KiCad 9 | KEMET | C320C104K5R5TA | 399-4467-1-ND | 80-C320C104K5R | 89K8172 | — |
| 22 | `TP1–TP6` | 6 | Test Point Loop | Keystone Miniature THT Scope Loops (GND, +5V, CLKs, Reset) | `Connector:TestPoint` | `TestPoint:TestPoint_Loop_D2.50mm_Drill1.0mm` | Built-in KiCad 9 | Keystone Electronics | 5000 / 5001 / 5002 | 36-5000-ND | 534-5000 | 36M7320 | — |
| 23 | `U4` | 1 | Z84C0004PEG | Z80 CMOS Microprocessor 4.0 MHz, 8-bit, 40-Pin DIP | `CPU:Z80CPU` | `Package_DIP:DIP-40_W15.24mm` | Built-in KiCad 9 | Zilog / Littelfuse | Z84C0004PEG | 269-4674-ND | 692-Z84C0004PEG | 87F8548 | Datasheets/Zilog_Z84C00_Product_Specification.pdf |
| 24 | `SKT_U4` | 1 | DIP-40 Socket | 40-Pin DIP IC Socket, 15.24 mm Row Spacing | `Mechanical / Socket (Combined w/ U4)` | `Package_DIP:DIP-40_W15.24mm` | Built-in KiCad 9 | TE Connectivity | 1-2199298-6 | A100192-ND | 571-1-2199298-6 | 16M4546 | — |
| 25 | `C10` | 1 | 100 nF 50V | Ceramic Bypass Cap for U4 Z80 CPU (Pin 11) | `Device:C` | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P5.00mm` | Built-in KiCad 9 | KEMET | C320C104K5R5TA | 399-4467-1-ND | 80-C320C104K5R | 89K8172 | — |
| 26 | `RN1` | 1 | 10 kΩ × 5 | Bussed Resistor Network (SIP-6, 2.54 mm pitch), Pin 1 Common VCC | `Device:R_Network05` | `Resistor_THT:R_Array_SIP6` | Built-in KiCad 9 | Bourns | 4606X-101-103LF | 4606X-101-103LF-ND | 652-4606X-1LF-10K | 14M0660 | Datasheets/Bourns_4600X.pdf |
| 27 | `TP7–TP13` | 7 | Test Point Loop | Scope Loops (/MREQ, /IORQ, /RD, /WR, /M1, /WAIT, /INT) | `Connector:TestPoint` | `TestPoint:TestPoint_Loop_D2.50mm_Drill1.0mm` | Built-in KiCad 9 | Keystone Electronics | 5003 / 5002 | 36-5003-ND | 534-5003 | 36M7323 | — |
| 28 | `D8` | 1 | Red LED 3mm | 3.0 mm (T-1) Through-Hole Red Diffused HALT LED (`~{HALT}`) | `Device:LED` | `LED_THT:LED_D3.0mm` | Built-in KiCad 9 | Kingbright | WP7104ID | 754-1265-ND | 604-WP7104ID | — | Datasheets/Kingbright_WP7104ID_Red_LED.pdf |
| 29 | `R8` | 1 | 1.0 kΩ | Metal Film Resistor 1/4W 1% Axial (`D8` Z80 `~{HALT}` LED Limiter) | `Device:R` | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` | Built-in KiCad 9 | Yageo | MFR-25FTE52-1K | 1.0KXBK-ND | 603-MFR-25FTE52-1K | 38K0344 | — |
| 30 | `U5` | 1 | SN74HCT139N | Dual 2-to-4 Line Decoder (Memory + Latch Write Decode) | `74xx:74LS139` | `Package_DIP:DIP-16_W7.62mm` | Built-in KiCad 9 | Texas Instruments | SN74HCT139N | 296-1603-5-ND | 595-SN74HCT139N | 08F9082 | Datasheets/TI_SN74HCT139.pdf |
| 31 | `SKT_U5` | 1 | DIP-16 Socket | 16-Pin DIP IC Socket, 7.62 mm Row Spacing | `Mechanical / Socket (Combined w/ U5)` | `Package_DIP:DIP-16_W7.62mm` | Built-in KiCad 9 | TE Connectivity | 1-2199298-3 | A100189-ND | 571-1-2199298-3 | 16M4543 | — |
| 32 | `U6` | 1 | SN74HCT138N | 3-to-8 Line I/O Decoder (/G2B = A5 + A6 + A7) | `74xx:74LS138` | `Package_DIP:DIP-16_W7.62mm` | Built-in KiCad 9 | Texas Instruments | SN74HCT138N | 296-1602-5-ND | 595-SN74HCT138N | 08F9081 | Datasheets/TI_SN74HCT138.pdf |
| 33 | `SKT_U6` | 1 | DIP-16 Socket | 16-Pin DIP IC Socket, 7.62 mm Row Spacing | `Mechanical / Socket (Combined w/ U6)` | `Package_DIP:DIP-16_W7.62mm` | Built-in KiCad 9 | TE Connectivity | 1-2199298-3 | A100189-ND | 571-1-2199298-3 | 16M4543 | — |
| 34 | `U7` | 1 | AT28C256-15PU | 32KB (256Kbit) Parallel EEPROM 150ns, 28-Pin DIP | `Memory_EEPROM:28C256` | `Package_DIP:DIP-28_W15.24mm` | Built-in KiCad 9 | Microchip Technology | AT28C256-15PU | AT28C256-15PU-ND | 556-AT28C256-15PU | 68K3217 | Datasheets/Microchip_AT28C256.pdf |
| 35 | `SKT_U7` | 1 | DIP-28 Socket | 28-Pin Universal ROM Socket, 15.24 mm Row Spacing | `Mechanical / Socket (Combined w/ U7)` | `Package_DIP:DIP-28_W15.24mm` | Built-in KiCad 9 | TE Connectivity | 1-2199298-5 | A100191-ND | 571-1-2199298-5 | 16M4545 | — |
| 36 | `U8` | 1 | AS6C62256-55PCN | 32KB (256Kbit) Low Power Static RAM 55ns, 28-Pin DIP | `Memory_RAM:CY62256-70PC` | `Package_DIP:DIP-28_W15.24mm` | Built-in KiCad 9 | Alliance Memory | AS6C62256-55PCN | 1450-1196-ND | 913-AS6C62256-55PCN | 88W2822 | Datasheets/Alliance_AS6C62256_SRAM.pdf |
| 37 | `SKT_U8` | 1 | DIP-28 Socket | 28-Pin DIP IC Socket, 15.24 mm Row Spacing | `Mechanical / Socket (Combined w/ U8)` | `Package_DIP:DIP-28_W15.24mm` | Built-in KiCad 9 | TE Connectivity | 1-2199298-5 | A100191-ND | 571-1-2199298-5 | 16M4545 | — |
| 38 | `JP1, JP2` | 2 | 1×3 Header + Shunt | ROM Type (JP_ROM_TYPE) & Write-Protect (JP_ROM_WP) Jumpers | `Connector_Generic:Conn_01x03` | `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical` | Built-in KiCad 9 | Würth Elektronik | 61300311121 + 60900213410 | 732-5316-ND / 732-2259-ND | 710-61300311121 | 48P9813 | — |
| 39 | `C11–C14` | 4 | 100 nF 50V | Ceramic Bypass Caps for U5–U8 | `Device:C` | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P5.00mm` | Built-in KiCad 9 | KEMET | C320C104K5R5TA | 399-4467-1-ND | 80-C320C104K5R | 89K8172 | — |
| 40 | `U9` | 1 | CP82C55A-5Z | CMOS Programmable Peripheral Interface (PPI) 24 I/O Lines, 40-Pin DIP | `Interface:8255` | `Package_DIP:DIP-40_W15.24mm` | Built-in KiCad 9 | Renesas / Intersil | CP82C55A-5Z | CP82C55A-5Z-ND | 968-CP82C55A-5Z | 34C1518 | Datasheets/82C55A.pdf |
| 41 | `SKT_U9` | 1 | DIP-40 Socket | 40-Pin DIP IC Socket, 15.24 mm Row Spacing | `Mechanical / Socket (Combined w/ U9)` | `Package_DIP:DIP-40_W15.24mm` | Built-in KiCad 9 | TE Connectivity | 1-2199298-6 | A100192-ND | 571-1-2199298-6 | 16M4546 | — |
| 42 | `C15` | 1 | 100 nF 50V | Ceramic Bypass Cap for U9 (Pin 26) | `Device:C` | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P5.00mm` | Built-in KiCad 9 | KEMET | C320C104K5R5TA | 399-4467-1-ND | 80-C320C104K5R | 89K8172 | — |
| 43 | `J2` | 1 | 26-Pin Box Header | 26-Pin (2×13) 2.54 mm Horizontal Right-Angle Shrouded Header | `Connector_Generic:Conn_02x13_Odd_Even` | `Connector_IDC:IDC-Header_2x13_P2.54mm_Horizontal` | Built-in KiCad 9 | Amphenol / FCI | 71600-026LF | 609-3252-ND | 649-71600-026LF | 24M1629 | — |
| 44 | `JP3` | 1 | 1×3 Header + Shunt | GPIO Pin 26 Power Select (JP_GPIO_PWR: +5V / GND) | `Connector_Generic:Conn_01x03` | `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical` | Built-in KiCad 9 | Würth Elektronik | 61300311121 + 60900213410 | 732-5316-ND / 732-2259-ND | 710-61300311121 | 48P9813 | — |
| 45 | `U10` | 1 | TL16C550CN | 16550 UART with 16-Byte FIFO, 40-Pin DIP | `Interface_UART:16550` | `Package_DIP:DIP-40_W15.24mm` | Built-in KiCad 9 | Texas Instruments | TL16C550CN | 296-1798-5-ND | 595-TL16C550CN | 08F7965 | Datasheets/TI_TL16C550C.pdf |
| 46 | `SKT_U10` | 1 | DIP-40 Socket | 40-Pin DIP IC Socket, 15.24 mm Row Spacing | `Mechanical / Socket (Combined w/ U10)` | `Package_DIP:DIP-40_W15.24mm` | Built-in KiCad 9 | TE Connectivity | 1-2199298-6 | A100192-ND | 571-1-2199298-6 | 16M4546 | — |
| 47 | `U11` | 1 | MAX232N | Dual RS-232 Driver/Receiver with ±10V Charge Pump, 16-Pin DIP | `Interface_UART:MAX232` | `Package_DIP:DIP-16_W7.62mm` | Built-in KiCad 9 | Texas Instruments | MAX232N | 296-1402-5-ND | 595-MAX232N | 08F7925 | Datasheets/TI_MAX232.pdf |
| 48 | `SKT_U11` | 1 | DIP-16 Socket | 16-Pin DIP IC Socket, 7.62 mm Row Spacing | `Mechanical / Socket (Combined w/ U11)` | `Package_DIP:DIP-16_W7.62mm` | Built-in KiCad 9 | TE Connectivity | 1-2199298-3 | A100189-ND | 571-1-2199298-3 | 16M4543 | — |
| 49 | `C16, C17` | 2 | 100 nF 50V | Ceramic Bypass Caps for U10 (16C550) & U11 (MAX232N) | `Device:C` | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P5.00mm` | Built-in KiCad 9 | KEMET | C320C104K5R5TA | 399-4467-1-ND | 80-C320C104K5R | 89K8172 | — |
| 50 | `C18–C21` | 4 | 1.0 µF 50V | Ceramic Charge-Pump Capacitors for U11 (MAX232N), X7R | `Device:C` | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P5.00mm` | Built-in KiCad 9 | KEMET | C322C105K5R5TA | 399-9870-ND | 80-C322C105K5R | — | — |
| 51 | `R2, R3` | 2 | 1.0 kΩ | Metal Film Resistors 1/4W 1% (Serial RX Contention Isolation) | `Device:R` | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` | Built-in KiCad 9 | Yageo | MFR-25FTE52-1K | 1.0KXBK-ND | 603-MFR-25FTE52-1K | 38K0344 | — |
| 52 | `J3` | 1 | DE-9 Male R/A | D-Sub 9-Pin Male Horizontal Right-Angle Connector, DTE Pinout | `Connector:DE9_Pins` | `Connector_Dsub:DSUB-9_Pins_Horizontal_P2.77x2.84mm_EdgePinOffset9.90mm_Housed_MountingHolesOffset11.32mm` | Built-in KiCad 9 | NorComp | 172-E09-103R001 | 172-E09-103R001-ND | 585-172-E09-103R001 | 87F6675 | Datasheets/NorComp_172-E_Series_DE9.pdf |
| 53 | `J4` | 1 | 6-Pin TTL R/A | 6-Pin 1×6 2.54 mm Horizontal Right-Angle Header (DTECH Mating) | `Connector_Generic:Conn_01x06` | `Connector_PinHeader_2.54mm:PinHeader_1x06_P2.54mm_Horizontal` | Built-in KiCad 9 | Würth Elektronik | 61300611021 | 732-5327-ND | 710-61300611021 | 48P9816 | — |
| 54 | `JP4` | 1 | 1×2 Header + Shunt | UART Interrupt Enable Jumper (JP_INT: /UART_INT to /INT) | `Connector_Generic:Conn_01x02` | `Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical` | Built-in KiCad 9 | Würth Elektronik | 61300211121 + 60900213410 | 732-5315-ND / 732-2259-ND | 710-61300211121 | 48P9812 | — |
| 55 | `D7` | 1 | Red LED 3mm | 3.0 mm (T-1) Through-Hole Red Diffused Status LED (`~{UART_OUT1}`) | `Device:LED` | `LED_THT:LED_D3.0mm` | Built-in KiCad 9 | Kingbright | WP7104ID | 754-1265-ND | 604-WP7104ID | — | Datasheets/Kingbright_WP7104ID_Red_LED.pdf |
| 56 | `R7` | 1 | 1.0 kΩ | Metal Film Resistor 1/4W 1% Axial (`D7` UART Status LED Limiter) | `Device:R` | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` | Built-in KiCad 9 | Yageo | MFR-25FTE52-1K | 1.0KXBK-ND | 603-MFR-25FTE52-1K | 38K0344 | — |
| 57 | `U12` | 1 | SN74HCT273N | Octal D-Type Flip-Flop w/ Reset Clear, 20-Pin DIP | `74xx:74LS273` | `Package_DIP:DIP-20_W7.62mm` | Built-in KiCad 9 | Texas Instruments | SN74HCT273N | 296-1607-5-ND | 595-SN74HCT273N | 08F9086 | Datasheets/TI_SN74HCT273.pdf |
| 58 | `SKT_U12` | 1 | DIP-20 Socket | 20-Pin DIP IC Socket, 7.62 mm Row Spacing | `Mechanical / Socket (Combined w/ U12)` | `Package_DIP:DIP-20_W7.62mm` | Built-in KiCad 9 | TE Connectivity | 1-2199298-4 | A100190-ND | 571-1-2199298-4 | 16M4544 | — |
| 59 | `U13, U14` | 2 | SN74HCT32N | Quad 2-Input Positive-OR Gate (CS Qual, `U6 /G2B` & `U12` Lock), 14-Pin DIP | `74xx:74LS32` | `Package_DIP:DIP-14_W7.62mm` | Built-in KiCad 9 | Texas Instruments | SN74HCT32N | 296-1601-5-ND | 595-SN74HCT32N | 08F9084 | Datasheets/TI_SN74HCT32.pdf |
| 60 | `SKT_U13, SKT_U14` | 2 | DIP-14 Socket | 14-Pin DIP IC Socket, 7.62 mm Row Spacing | `Mechanical / Socket (Combined w/ U13, U14)` | `Package_DIP:DIP-14_W7.62mm` | Built-in KiCad 9 | TE Connectivity | 1-2199298-2 | A100188-ND | 571-1-2199298-2 | 16M4542 | — |
| 61 | `C22–C24` | 3 | 100 nF 50V | Ceramic Bypass Caps for U12 (Pin 20), U13 (Pin 14), and U14 (Pin 14) | `Device:C` | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P5.00mm` | Built-in KiCad 9 | KEMET | C320C104K5R5TA | 399-4467-1-ND | 80-C320C104K5R | 89K8172 | — |
| 62 | `R4, R5` | 2 | 10 kΩ | Metal Film Resistor 1/4W 1% Axial (`R4`: `U6 /G2B` Pull-Down; `R5`: `Q1` Base Limiter) | `Device:R` | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` | Built-in KiCad 9 | Yageo | MFR-25FTE52-10K | 10.0KXBK-ND | 603-MFR-25FTE52-10K | 38K0338 | — |
| 63 | `R6` | 1 | 1.0 kΩ | Metal Film Resistor 1/4W 1% Axial (`Q1` Collector Pull-Up to `+5V` for SBC `~{BUSREQ}`) | `Device:R` | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` | Built-in KiCad 9 | Yageo | MFR-25FTE52-1K | 1.0KXBK-ND | 603-MFR-25FTE52-1K | 38K0344 | — |
| 64 | `Q1` | 1 | 2N3904 | NPN General Purpose Transistor, TO-92 (`~{BUSREQ}` Open-Collector Inverter) | `Transistor_BJT:2N3904` | `Package_TO_SOT_THT:TO-92_Inline` | Built-in KiCad 9 | onsemi | 2N3904BU | 2N3904FS-ND | 512-2N3904BU | 09F1811 | Datasheets/onsemi_2N3904.pdf |
| 65 | `C25` | 1 | 100 pF 50V | Monolithic Ceramic Capacitor, C0G/NP0 (`Q1` Base to `GND` Handover Filter) | `Device:C` | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P5.00mm` | Built-in KiCad 9 | KEMET | C315C101J5G5TA | 399-4243-ND | 80-C315C101J5G | — | — |
| 66 | `J5` | 1 | 50-Pin Box Header | 50-Pin (2×25) Odd/Even Horizontal Hooded Expansion Header | `Connector_Generic:Conn_02x25_Odd_Even` | `Connector_IDC:IDC-Header_2x25_P2.54mm_Horizontal` | Built-in KiCad 9 | Würth Elektronik / Amphenol / Generic | 61205021721 / 71600-050LF / 2.54mm 2x25 R/A Box Header | 732-5414-ND / Amazon / eBay / AliExpress | 710-61205021721 | — | Datasheets/61205021721.pdf |
| 67 | `H1–H4` | 4 | M3 Standoffs | M3 × 10 mm Hex Brass Standoffs + Screws + Rubber Feet | `Mechanical:MountingHole` | `MountingHole:MountingHole_3.2mm_M3` | Built-in KiCad 9 | Keystone Electronics | 8400 + 9900 | 36-8400-ND | 534-8400 | 36M8400 | — |
| 68 | `EXT_PWR` | 1 | QAWA-24-12-US01 | 12V DC 2A Wall Adapter, 5.5×2.1 mm Center-Positive Plug | `Schematic Note Only` | `External Wall Adapter` | External Note | Qualtek | QAWA-24-12-US01 | QAWA-24-12-US01-ND | 702-QAWA-24-12-US01 | 28AC7789 | Datasheets/QAWA-24%20Series.pdf |
| 69 | `EXT_SER` | 1 | DTECH DT-9008 | USB to TTL 5V Serial Cable (FT232RL, 6-Pin Female) | `Schematic Note Only` | `External USB-TTL Cable` | External Note | DTECH | DT-9008 | Amazon / eBay | Non-Catalog | Non-Catalog | Datasheets/DS_TTL-232R_CABLES.pdf |
| 70 | `EXT_RS232` | 1 | DTECH DT-5002B | USB to RS-232 DE-9 Female Serial Adapter Cable | `Schematic Note Only` | `External USB-RS232 Cable` | External Note | DTECH | DT-5002B | Amazon / eBay | Non-Catalog | Non-Catalog | — |
