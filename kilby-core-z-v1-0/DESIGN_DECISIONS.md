# Kilby Computer System — Project Decisions & Specifications Record

> **Overview & Quick Specs:** See [`README.md`](README.md) for project background, hardware summary, and repository layout.  
> **Revision:** 1.8  
> **Last Updated:** 2026-12-14  
> **License:** BSD 3-Clause License (`Copyright (c) 2026, lynchaj`) — see [`LICENSE`](LICENSE)  
> **Repository:** https://github.com/lynchaj/kilby  
> **Target CAD Tool:** KiCad 10 (10.0.8) on Debian Linux 13 (amd64)  
> **Autorouter:** Freerouting 2.6.0 (Specctra DSN / SES workflow)  
> **PCB Fabricator:** JLCPCB Standard 2-Layer Process  
> **Measurement System:** **Strictly Metric (SI: mm / µm)**  
> **Workspace Directory:** `/home/lynchaj/Projects/kilby`

---

## 1. Project Constraints & Governance Policies
- **Open-Source License:** Released under the **BSD 3-Clause License** (`Copyright (c) 2026, lynchaj`; see `LICENSE`).
- **Measurement Standard:** **100% Metric (SI)**. All PCB dimensions, trace widths, clearances, component pitches, drill sizes, keep-outs, and grid coordinates are strictly specified in millimeters (mm) or micrometers (µm).
- **File & Data Retention Policy:** All project files, schematics, PCB layouts, libraries, documentation, and downloaded datasheets must strictly reside locally on the user's PC in `/home/lynchaj/Projects/kilby`.

---

## 2. System Architecture & Hardware Specifications

### 2.0 Hierarchical Schematic Organization (7 Sheets)
The clean-slate KiCad 10 schematic (`kilby-core-z-v1-0.kicad_sch`, Root UUID `00000000-0000-0000-0000-000065000001`, A3) organizes the design into **7 subsystem sheets** (`01_` through `07_`) plus top-level M3 mounting holes (`H1`–`H4`):

| Sheet Name | Schematic File | UUID | Subsystem Scope |
| :--- | :--- | :--- | :--- |
| `01_Power_Clock` | `01_Power_Clock.kicad_sch` | `00000000-0000-0000-0000-000065010000` | Power input (`J1`), `SW1` slide switch, `LM7805` + `HS1`, `DS1813-5+` reset supervisor, `74HCT14` (`U3`), 4.0000 MHz & 1.8432 MHz oscillators, `TP1`–`TP6` |
| `02_CPU_Z80` | `02_CPU_Z80.kicad_sch` | `00000000-0000-0000-0000-000065020000` | `Z84C0004PEG` CPU core (`U4`), SIP-6 10kΩ bus pull-up network (`RN1`, pins 4–5 NC), `~{BUSREQ}` open-collector inverter (`Q1` `2N3904`, `R5`, `R6`, `C25`), `D8`/`R8` (`~{HALT}` 3.0 mm red LED), `A0`–`A15` / `D0`–`D7` bus breakouts, `TP7`–`TP13` |
| `03_Address_Decode` | `03_Address_Decode.kicad_sch` | `00000000-0000-0000-0000-000065030000` | `74HCT139` (`U5A` memory decode + `U5B` `$08–$0F` I/O sub-decode), `74HCT138` (`U6`, `/G2B = A5 + A6 + A7` diode wired-OR), **`74HCT273` config latch (`U12`, `Q4 = BUSREQ_EXT`)**, **`74HCT32` CS qualifier (`U13`)**, **`74HCT32` I/O gate, latch lock & bus interlock (`U14`)** |
| `04_Memory` | `04_Memory.kicad_sch` | `00000000-0000-0000-0000-000065040000` | 32 KB `AT28C256` EEPROM / `27C256` EPROM universal socket (`U7` w/ `JP1`, `JP2`) & 32 KB `AS6C62256` SRAM (`U8`) driven by qualified `/ROM_CS` & `/RAM_CS` |
| `05_Serial_UART` | `05_Serial_UART.kicad_sch` | `00000000-0000-0000-0000-000065050000` | `TL16C550CN` UART (`U10`), `MAX232N` (`U11`), horizontal DE-9 Male (`J3`), horizontal 6-pin TTL (`J4`), `R2`/`R3` contention isolation, `JP4` (`/INT`), `D6` (`~{UART_OUT2}` self-reset diode), `D7`/`R7` (`~{UART_OUT1}` 3.0 mm red status LED) |
| `06_Parallel_IO` | `06_Parallel_IO.kicad_sch` | `00000000-0000-0000-0000-000065060000` | `CP82C55A-5Z` PPI (`U9`), `C15` decoupling, 26-pin horizontal shrouded box header (`J2`), `JP3` (`JP_GPIO_PWR`) power selector |
| `07_Expansion_Bus` | `07_Expansion_Bus.kicad_sch` | `00000000-0000-0000-0000-000065070000` | **50-pin (2×25) reverse-safe horizontal hooded expansion connector (`J5`)** with mid-connector symmetric `+5V`/`GND` (`17, 18` ↔ `34, 33`), full Z80 bus, `ROM_DIS`/`RAM_DIS`, `EXT_BUS_GRANT` (Pin 24), `CFG_Q5–Q7`, and `~{EXP_CS0–1}` |

*(External cables and wall adapters such as `Qualtek QAWA-24-12-US01`, `DTECH DT-9008`, and `DTECH DT-5002B` are documented as schematic/PCB notes rather than BOM schematic symbols.)*

### 2.1 Central Processing Unit (CPU)
- **Processor:** Z80 CPU (CMOS `Z84C0004PEG` preferred, 40-pin DIP, socketed, 2.54 mm pin pitch, 15.24 mm row spacing).
- **Architecture:** 8-bit data bus, 16-bit address bus, dedicated I/O address space via `/IORQ`.
- **Clock:** **4.0000 MHz** canned TTL crystal oscillator (`X1`, socketed DIP-8 footprint, 2.54 mm pitch).
- **Interrupt & Bus Control Biasing:**
  - `/NMI`, `/WAIT`: Permanently pulled HIGH to `+5V` via `RN1` (10kΩ SIP-6 network; `RN1` Pins 4 and 5 are marked `no_connect`).
  - `/BUSREQ`: Disconnected from `RN1`; driven by open-collector NPN transistor `Q1` (`2N3904`) with a `1.0 kΩ` pull-up resistor (`R6`) to `+5V` (defaulting HIGH at reset). See Section 2.11 for the external Z80 CPU bus arbitration interlock.
  - `/INT`: Pulled HIGH to `+5V` via `RN1` (guaranteeing it is never floating when disconnected).
  - Scope test points provided for `/WAIT` (`TP12`) and `/INT` (`TP13`).
- **HALT Indicator LED (`U4` Pin 18, `~{HALT}` + `D8` + `R8`):** Active-low `~{HALT}` drives a 3.0 mm red diffused LED (`D8`) through a `1.0 kΩ` current-limiting resistor (`R8`) to `+5V` (`+5V` $\to$ `R8` $\to$ `D8` anode, `D8` cathode $\to$ `~{HALT}`). During normal execution `~{HALT}` is HIGH (`D8` OFF); when the Z80 executes a `HALT` instruction `~{HALT}` goes LOW (`D8` ON, ~3 mA), providing immediate visual halt indication without affecting `J5` Pin 16 (`~{HALT}`) reverse-install safety.
- **Hardware Interrupt Jumper (`JP4` / `JP_INT` - 2-pin header, 2.54 mm pitch):**
  - **Jumper Removed (Default for Initial Labs):** Z80 `/INT` is held firmly HIGH (`+5V`). System operates strictly in polling mode with zero risk of interrupt race conditions.
  - **Jumper Installed (Advanced Labs):** Connects active-low inverted UART interrupt line (`/UART_INT`) to Z80 `/INT`, enabling interrupt-driven I/O.
- **Packaging & Socketing:** 100% Through-Hole DIP; dual-leaf or machined IC sockets for all active DIP ICs and canned oscillators (14 total DIP sockets).

### 2.2 Logic Family & Component Interfacing Standards
- **Logic Family:** **74HCT Series** (TTL-level CMOS: `74HCT14`, `74HCT139`, `74HCT138`, `74HCT273`, `74HCT32`) used for all glue logic, decoders, latches, and inverters:
  - Ensures 100% guaranteed voltage threshold compatibility with TTL/NMOS/CMOS output levels ($V_{OH} \ge 2.4\text{ V}$, $V_{IH} = 2.0\text{ V}$, $V_{IL} = 0.8\text{ V}$).
  - Minimizes power consumption while preserving steep CMOS switching edges and high noise margins.
- **Unused Input Termination Policy (Zero Floating CMOS Inputs):**
  - **All unused active-low inputs** must be pulled HIGH to `+5V` (via pull-up resistors or resistor network). In particular, unused `TL16C550CN` (`U10`) modem inputs `/DSR` (Pin 37), `/DCD` (Pin 38), and `/RI` (Pin 39) must be pulled HIGH to `+5V` (and any spare `74HCT14` inverter inputs tied to `GND`).
  - **All unused active-high inputs** must be tied directly to `GND`.
- **Bussed Resistor Network Policy (SIP Packages, 2.54 mm pitch):**
  - Wherever **four or more common-value resistors share a common rail** (such as `+5V` pull-ups for Z80 bus control lines), use a Single In-line Package (SIP) bussed resistor network (`RN1`: Bourns `4606X-101-103LF`, 6-pin common bus, 2.54 mm pitch).

### 2.3 Memory Subsystem & Universal ROM Socketing
- **Memory Map (Fixed 64 KB Total):**
  - **ROM:** 32 KB fixed (`$0000 – $7FFF`). Mapped to low memory to accommodate Z80 power-on reset vector at `$0000`.
  - **RAM:** 32 KB static RAM fixed (`$8000 – $FFFF`).
- **Memory Address Decoding (`U5A` `74HCT139` + `U13` Qualification):**
  - `U5A` decodes `A15` qualified with `/MREQ` (`/1G = /MREQ`, `1A = A15`, `1B = GND`):
    - `A15 = 0` and `/MREQ = 0` $\to$ `/ROM_CS_RAW` (Active Low).
    - `A15 = 1` and `/MREQ = 0` $\to$ `/RAM_CS_RAW` (Active Low).
  - Both raw selects pass through `U13` (`74HCT32`) qualification gates with `U12` (`Q0`, `Q1`) before driving `U7` `/CE` and `U8` `/CS`.
  - Zero wait states required at 4 MHz ($T_{cyc} = 250\text{ ns}$; 55 ns SRAM / 150 ns EEPROM).
- **Universal 28-Pin ROM Socket Configuration (EPROM 27C256 vs. EEPROM 28C256):**
  - Controlled by two adjacent 2.54 mm pitch jumpers to eliminate risk of shorting address lines to `+5V`:
  - **1. ROM Type Jumper (`JP1` / `JP_ROM_TYPE` - 3-pin, 2.54 mm pitch):**
    - **Pins 1–2 (EEPROM 28C256 Mode):** Socket Pin 1 connects to `A14`; Socket Pin 27 routes to `JP2`.
    - **Pins 2–3 (EPROM 27C256 Mode):** Socket Pin 1 connects to `+5V` ($V_{PP}$); Socket Pin 27 routes directly to `A14`.
  - **2. In-Circuit Reprogramming Protection Jumper (`JP2` / `JP_ROM_WP` - 3-pin, 2.54 mm pitch):**
    - Active when 28C256 EEPROM mode is selected:
      - **Pins 1–2 (Write-Protect):** Ties `/WE` (Pin 27) HIGH to `+5V` (hardware write lock).
      - **Pins 2–3 (Write-Enable):** Connects `/WE` (Pin 27) to Z80 `/WR` strobe for in-circuit flashing.

### 2.4 Parallel I/O Subsystem (`06_Parallel_IO.kicad_sch`)
- **IC:** 82C55 / 8255 Programmable Peripheral Interface (`U9`: `CP82C55A-5Z`, 40-pin DIP, socketed, 2.54 mm pitch, 15.24 mm row spacing, with `C15` 100 nF ceramic decoupling capacitor).
- **I/O Port Address Allocation:**
  - Base address: `$08 – $0B` (Port A, Port B, Port C, Control Register), occupying `U5B 2Y0` (`$08–$0B`, sub-decoded from `U6 Y1`), qualified through `U13` with `U12 Q2`.
- **Reset Inversion:** 8255 requires active-HIGH reset; driven via `RESET_HIGH` from `U3` (`74HCT14`).
- **External GPIO Connector (`J2`):**
  - Form factor: **26-pin (13×2 / 2×13) horizontal right-angle 2.54 mm pitch shrouded box header** (`Connector_IDC:IDC-Header_2x13_P2.54mm_Horizontal`) pointing outward over the right PCB edge.
  - **Exact Pinout Map (Odd / Even Interleaved):**
    - **Odd Pins 1, 3, 5, 7, 9, 11, 13, 15:** Port A (`PA0`–`PA7`)
    - **Even Pins 2, 4, 6, 8, 10, 12, 14, 16:** Port B (`PB0`–`PB7`)
    - **Pins 17 – 24:** Port C (`17: PC0`, `18: PC1`, `19: PC2`, `20: PC3`, `21: PC4`, `22: PC5`, `23: PC6`, `24: PC7`)
    - **Pin 25:** Dedicated Ground (`GND`)
    - **Pin 26:** Selectable Power/Ground (`GPIO_PWR_SELECT`) via 3-pin jumper (`JP3` / `JP_GPIO_PWR`, 2.54 mm pitch):
      - **Pins 1–2 (Default):** **VCC (`+5V`)** delivered to Pin 26 (250 mA max budget).
      - **Pins 2–3:** **Ground (`GND`)** delivered to Pin 26.

### 2.5 Serial Communications & Hardware Handshaking (`05_Serial_UART.kicad_sch`)
- **IC:** 16C550 / 16550 UART with 16-Byte FIFO (`U10`: `TL16C550CN`, 40-pin DIP, socketed, 2.54 mm pitch, 15.24 mm row spacing).
- **Interrupt Output Inversion:** Active-high `INTR` (Pin 30) is inverted via a **single-transistor open-collector inverter** to generate active-low `/UART_INT`, routed to Pin 1 of `JP4` (`JP_INT`) so external `J5` expansion devices can safely wire-OR `/INT`.
- **I/O Port Address Allocation:**
  - Base address: `$00 – $07` (8 registers), occupying `U6 Y0`, qualified through `U13` with `U12 Q3`.
  - Unused chip selects (`CS0`, `CS1`) tied HIGH to `+5V`; `/CS2` driven by qualified `/SIO_CS`.
- **Baud Rate Clock:** Dedicated **1.8432 MHz** canned TTL crystal oscillator (`X2`, socketed DIP-8) feeding `XIN`/`RCLK` for 0% baud rate error from 9600 to 115200 bps.
- **Reset Inversion:** Driven in parallel with 8255 from `RESET_HIGH`.
- **Self-Reset Capability (`U10` Pin 31, `~{UART_OUT2}` + `D6`):** `~{UART_OUT2}` connects to `~{RESET}` through a `1N5819` Schottky protection diode (`D6`: **cathode** to `~{UART_OUT2}`, **anode** to `~{RESET}`). On hardware reset, `U10` clears `MCR` bit 3 (`OUT2 = 0`), holding `~{UART_OUT2}` HIGH so `D6` is reverse-biased and isolates `U10` when `U2`/`SW2` pulls `~{RESET}` LOW. Writing `MCR` bit 3 = `1` drives `~{UART_OUT2}` LOW, forward-biasing `D6` ($V_F \approx 0.3\text{ V} < V_{IL}$) to pull `~{RESET}` LOW and trigger a full ~150 ms `DS1813-5+` (`U2`) system reset.
- **Software Status LED (`U10` Pin 34, `~{UART_OUT1}` + `D7` + `R7`):** `~{UART_OUT1}` drives a 3.0 mm red diffused status LED (`D7`) through a `1.0 kΩ` current-limiting resistor (`R7`) to `+5V` (`+5V` $\to$ `R7` $\to$ `D7` anode, `D7` cathode $\to$ `~{UART_OUT1}`). On hardware reset, `U10` clears `MCR` bit 2 (`OUT1 = 0`), holding `~{UART_OUT1}` HIGH (`D7` OFF); writing `MCR` bit 2 = `1` drives `~{UART_OUT1}` LOW (`D7` ON, ~3 mA), providing a software-controllable diagnostic/heartbeat indicator.
- **Spare UART Output (`U10` Pin 33):** `~{UART_DTR}` is left unconnected (`no_connect`) on `05_Serial_UART.kicad_sch` (sacrificed from `J5` as a lowest-priority signal in favor of full Z80 CPU bus + memory-disable + configuration signals).
- **Dual Physical Interfaces (Exclusive Operational Policy):**
  1. **RS-232 Port (`J3`):** Standard **DE-9 Male horizontal right-angle connector with DTE pinout** (`NorComp 172-E09-103R001`) driven by `MAX232N` (`U11`, socketed DIP-16) with 1.0 µF charge-pump capacitors (`C18`–`C21`).
     - **5-wire Connection:** `Pin 2 = RXD`, `Pin 3 = TXD`, `Pin 5 = GND`, `Pin 7 = RTS`, `Pin 8 = CTS`. Pins `1, 4, 6, 9` left open.
  2. **TTL Serial Port (`J4`):** 2.54 mm pitch horizontal right-angle 6-pin header (`PinHeader_1x06_P2.54mm_Horizontal`) mating directly with **DTECH `DT-9008` USB to TTL 5V FT232RL Adapter Cable**:
     - **Pin 1 (`GND`):** System Ground $\leftrightarrow$ DTECH Black
     - **Pin 2 (`CTS`):** 16C550 `/RTS` (Pin 32) $\to$ DTECH Brown (CTS in to PC)
     - **Pin 3 (`VCC`):** System `+5V` $\leftrightarrow$ DTECH Red
     - **Pin 4 (`TXD`):** DTECH Orange (TXD out of PC) $\to$ 16C550 `SIN` (Pin 10, RX)
     - **Pin 5 (`RXD`):** 16C550 `SOUT` (Pin 11, TX) $\to$ DTECH Yellow (RXD in to PC)
     - **Pin 6 (`RTS`):** DTECH Green (RTS out of PC) $\to$ 16C550 `/CTS` (Pin 36)
- **Exclusive Operational Mandate & Silkscreen Warning:**
  - Operator may connect **either TTL Serial (`J4`) OR DE-9 RS-232 (`J3`), NEVER both simultaneously**.
  - Silkscreen text on `F.Silk` placed **vertically along the right-hand edge connectors (`J4`–`J3` corridor)** clear of `U7` (`AT28C256`): `CONNECT EITHER TTL (J4) OR RS-232 (J3) - NOT BOTH`.
- **Contention Prevention Isolation:** Series `1.0 kΩ` resistors (`R2`, `R3`) placed between MAX232 receiver outputs (`R1OUT` / `R2OUT`) and 16C550 `SIN` / `/CTS` to prevent driver damage if both cables are accidentally attached.

### 2.6 Power Supply, Protection & Decoupling Architecture
- **System Current Draw Budget:**
  - Onboard Core (Z80, 82C55, 16C550, ROM, SRAM, 74HCT glue including `U12`–`U14`, dual oscillators, LEDs `D3`/`D7`/`D8`): **~150 mA** max.
  - External GPIO + Expansion `+5V` Current Allocation: **250 mA** max.
  - **Total 5V System Current:** **~400 mA (0.4 A – 0.5 A peak)**.
- **Power Switch (`SW1`):** SPDT Power Slide Switch rated **5A @ 28VDC** (`E-Switch 500SSP1S1M2QEA`), custom footprint `kilby-core-z-v1-0:SW_Slide_Power_SPDT` (4.70 mm terminal pitch, 1.85 mm drills, 2.80 mm pads, external `ON`/`OFF` legends).
- **Input Source & Protection:**
  - **Wall Adapter:** **Qualtek `QAWA-24-12-US01`** (12.0 VDC @ 2.0 A, 5.5 × 2.1 mm center-positive barrel plug; supports 9.0–15.0 VDC).
  - **Input Jack (`J1`):** Horizontal 5.5 × 2.1 mm barrel jack (`CUI PJ-102AH`) in the **top-left PCB corner**.
  - **Switch (`SW1`):** Placed immediately below/adjacent to `J1` on the left PCB edge.
  - **Reverse Polarity & Filtering:** `D1` (`1N5819` Schottky) immediately after `SW1`, `C1` (220 µF 25V electrolytic), and `C2` (100 nF ceramic).
- **Voltage Regulation (`U1` + `HS1`):**
  - `LM7805` TO-220 (`L7805CV`, `Package_TO_SOT_THT:TO-220-3_Horizontal_TabDown`) with stamped aluminum heatsink `HS1` (`Aavid 577202B00000G`) mounted **horizontally** (tab-down, bolted flat to the PCB/heatsink) near the **top-left corner** for low profile, mechanical rigidity, and to keep hot regulator hardware away from operator hands near I/O ports.
  - Stability & Protection: `C3` (0.33 µF input), `C4` (47 µF output) + `C5` (100 nF output), and `D2` (`1N4001` reverse discharge diode across `VOUT`–`VIN`).
- **Power Indicator & Decoupling:** 3.0 mm Green LED (`D3`) with `1.0 kΩ` resistor (`R1`). Dedicated **100 nF ceramic bypass capacitor** (`C6`–`C17`, `C22`–`C24`) mounted adjacent to `VCC` on every active IC, supervisor, and oscillator, plus **1.0 µF ceramic charge-pump capacitors** (`C18`–`C21`) on `MAX232N` (`U11`).

### 2.7 Reset & Supervisory Circuitry
- **Reset Supervisor:** **Analog Devices / Maxim `DS1813-5+`** (`U2`, TO-92) providing active-low open-drain `/RESET` with internal pull-up, 4.62V brownout threshold, and integrated 150 ms pushbutton debounce for `SW2` (6.0 × 6.0 mm Omron `B3F-1000` tactile switch).
- **Software Self-Reset Input:** `U10` (`TL16C550CN`) `~{UART_OUT2}` (Pin 31) connects to `~{RESET}` via `D6` (`1N5819` Schottky protection diode, cathode to `~{UART_OUT2}`, anode to `~{RESET}`), allowing software to assert `~{RESET}` without driver contention.
- **Inverter Stage:** `U3` (`74HCT14`) generates active-HIGH `RESET_HIGH` required by 82C55 and 16C550.

### 2.8 Laboratory Instrumentation & Test Points
13 Keystone miniature through-hole test point loops (`TP1`–`TP13`):
- `TP1`: `GND` (Black) · `TP2`: `+5V` (Red) · `TP3`: `CPU_CLK` 4.0000 MHz (White) · `TP4`: `UART_CLK` 1.8432 MHz (White) · `TP5`: `/RESET` (White) · `TP6`: `RESET_HIGH` (White)
- `TP7`: `/MREQ` · `TP8`: `/IORQ` · `TP9`: `/RD` · `TP10`: `/WR` · `TP11`: `/M1` (Orange) · `TP12`: `/WAIT` · `TP13`: `/INT` (White)

### 2.9 Configuration Latch (`U12`), Self-Locking Clock (`U14B` + `U14C`), `U13` Qualification & `$00–$1F` I/O Gating (`U6` + `U5B`)
- **Devices Added:**
  - `U12`: `SN74HCT273N` Octal D-Type Flip-Flop with Clear (DIP-20 socketed, `74xx:74LS273`, `Package_DIP:DIP-20_W7.62mm`).
  - `U13`: `SN74HCT32N` Quad 2-Input Positive-OR Gate for Chip-Select Qualification (DIP-14 socketed, `74xx:74LS32`, `Package_DIP:DIP-14_W7.62mm`).
  - `U14`: `SN74HCT32N` Quad 2-Input Positive-OR Gate for I/O Upper-Address Gating, Latch Clock Lock & Bus Arbitration Interlock (`U14A` computes `A6 OR A7`; `U14B` qualifies `~{CFG_WR}`; `U14C` gates `CFG_CLK` with `CFG_Q5`; `U14D` ORs `~{BUSREQ_EXT}` with SBC `~{BUSACK}`) (DIP-14 socketed, `74xx:74LS32`, `Package_DIP:DIP-14_W7.62mm`).
  - `D4, D5` (`1N5819` Schottky diodes) + `R4` (`10 kΩ` 1/4W axial pull-down resistor): 2-diode wired-OR combining `U14A` (`A6 OR A7`) and Z80 `A5` into `U6` Pin 5 (`/G2B`).
- **I/O Port Decode & Upper-Address Gating (`U6` `SN74HCT138N` + `U5B` `SN74HCT139N`):**
  - `U6` enable inputs are wired as **`G1 = ~{M1}`** (Pin 6), **`/G2A = ~{IORQ}`** (Pin 4), and **`/G2B = A5 OR A6 OR A7`** (Pin 5), with select inputs **`A = A3`** (Pin 1), **`B = A4`** (Pin 2), and **`C = GND`** (Pin 3).
  - The `/G2B` wired-OR feeds `U14A` Pin 3 (`A6 OR A7`) through `D4` (`1N5819`) and Z80 `A5` through `D5` (`1N5819`), with both cathodes tied together to `U6` Pin 5 (`/G2B`) and pulled to `GND` via `R4` (`10 kΩ`).
  - This restricts `U6` strictly to **`$00–$1F`** (32 ports, zero mirroring), fitting all onboard SBC I/O within **`$00–$0F`** (16 ports) and cleanly reserving **`$20–$FF` (224 ports)** exclusively for expansion boards on `J5`:
    - `U6 Y0` (`$00–$07`): `~{SIO_CS_RAW}` (16C550 UART at `$00–$07`)
    - `U6 Y1` (`$08–$0F`): `~{IO_BLK1}` $\to$ `U5B` Pin 15 (`~{2G}`), with `2A = A2` (Pin 14) and `2B = GND` (Pin 13):
      - `U5B 2Y0` (Pin 12, `$08–$0B`): `~{PIO_CS_RAW}` (82C55 PPI at `$08–$0B`)
      - `U5B 2Y1` (Pin 11, `$0C–$0F`): `~{CFG_CS}` (`U12` `74HCT273` Config Latch, write-only)
      - `U5B 2Y2–2Y3` (Pins 10, 9): Spare (`no_connect`)
    - `U6 Y2` (`$10–$17`): `~{EXP_CS0}` $\to$ `J5` Pin 23
    - `U6 Y3` (`$18–$1F`): `~{EXP_CS1}` $\to$ `J5` Pin 28
    - `U6 Y4–Y7`: Unused (`C = GND`, `no_connect` in schematic)
- **Latch Data, Clocking & Self-Disable (`U12` `D0–D7` & Pin 11 `CLK` via `U14B` + `U14C`):**
  - `U12` inputs `D0–D7` connect directly to Z80 data bus `D0–D7` (write-only register at `$0C–$0F`).
  - `U14B` qualifies `~{CFG_CS}` (`U5B 2Y1`) with `~{WR}` to form `~{CFG_WR} = ~{CFG_CS} OR ~{WR}`.
  - `U14C` qualifies `~{CFG_WR}` with `CFG_Q5` (`U12` `Q5`) to form `CFG_CLK = ~{CFG_WR} OR CFG_Q5`, driving `U12` Pin 11 (`CLK`).
  - While `CFG_Q5 = 0` (reset default), `CFG_CLK` rises (`0 -> 1`) at the **end** of `OUT ($0C), A` when `~{WR}` rises, latching `D0–D7`.
  - **Lockout Caution:** Writing `D5 = 1` (`CFG_Q5 = 1`) forces `CFG_CLK` permanently HIGH, **disabling further writes to `U12` until a hardware system reset (`~{RESET}`)** clears `CFG_Q5 = 0`. Use with caution.
- **Reset Guarantee (`U12` Pin 1 `/CLR`):**
  - Tied directly to system `~{RESET}`. Upon power-up or manual reset (`SW2`), `Q0–Q7` asynchronously clear to **`0` (LOW)**.
- **Chip-Select Qualification Equations (`U13` `74HCT32`):**
  - `~{ROM_CS} = ~{ROM_CS_RAW} OR CFG_Q0` — `Q0 = 0` (reset default) enables 32 KB ROM (`$0000–$7FFF`); `Q0 = 1` disables ROM for external shadow RAM/ROM on `J5` *(software must execute from RAM before setting `Q0 = 1`)*.
  - `~{RAM_CS} = ~{RAM_CS_RAW} OR CFG_Q1` — `Q1 = 0` (reset default) enables 32 KB SRAM (`$8000–$FFFF`); `Q1 = 1` disables SRAM.
  - `~{PIO_CS} = ~{PIO_CS_RAW} OR CFG_Q2` — `Q2 = 0` (reset default) enables 82C55 PPI (`$08–$0B`); `Q2 = 1` disables PPI.
  - `~{SIO_CS} = ~{SIO_CS_RAW} OR CFG_Q3` — `Q3 = 0` (reset default) enables 16C550 UART (`$00–$07`); `Q3 = 1` disables UART.
- **Configuration Signals Routed to `J5`:** `CFG_Q0` (`ROM_DIS`, Pin 22) and `CFG_Q1` (`RAM_DIS`, Pin 29) allow expansion memory cards to detect onboard ROM/RAM shadowing; `U12 Q4` is renamed **`BUSREQ_EXT`** and drives the bus-grant interlock to produce `EXT_BUS_GRANT` on `J5` Pin 24 (see Section 2.11), while `CFG_Q5–Q7` route to `J5` Pins `25, 26, 27` (`CFG_Q5` doubles as latch-lock status).

### 2.10 50-Pin Reverse-Safe Horizontal Expansion Bus (`J5`) (`07_Expansion_Bus.kicad_sch`)
- **Connector:** 50-pin (2×25) odd/even horizontal right-angle shrouded box header (`Connector_Generic:Conn_02x25_Odd_Even`, `Connector_IDC:IDC-Header_2x25_P2.54mm_Horizontal`).
- **Mechanical Overhang:** Positioned as far left along the bottom PCB edge as possible without overlapping the lower-left M3 mounting hole (`H3`) and its `6.500 mm` keep-out. THT solder pads sit inside the bottom PCB margin while the **shrouded hood and external mating pins extend past the board-relative `Y = 100.0 mm` bottom PCB boundary** so internal PCB routing area remains spacious.

#### 2.10.1 Design Rationale & Signal Prioritization
To maximize future expansion capability within a 50-pin budget while protecting against student reverse-insertion errors on a powered backplane, signals are allocated in strict priority order:
1. **Power & Ground (4 pins — Mid-Connector Symmetric):** `+5V` and `GND` are placed at **`(17, 18)`** and **`(34, 33)`** instead of the outer corners. Under 180° reversal (`P ↔ 51 - P`), `17 (+5V) ↔ 34 (+5V)` and `18 (GND) ↔ 33 (GND)` match identically, while every signal pin sits within ≤8 columns (~20 mm) of a ground/power return for improved signal integrity (with `CPU_CLK` on Pin 35 adjacent to `GND` Pin 33 and `+5V` Pin 34).
2. **Full Z80 CPU Bus (38 pins — 100% Coverage):** Exposes every Z80 pin (`A0–A15`, `D0–D7`, `~{MREQ}`, `~{IORQ}`, `~{RD}`, `~{WR}`, `~{M1}`, `~{RFSH}`, `~{HALT}`, `CPU_CLK`, `~{BUSACK}`, `~{RESET}`, `~{INT}`, `~{NMI}`, `~{WAIT}`, `~{BUSREQ}`), adding `~{RFSH}` to support DRAM/refresh-aware expansion cards.
3. **Configuration Latch (`U12`, 6 pins):** Exposes `CFG_Q0` (`ROM_DIS`) and `CFG_Q1` (`RAM_DIS`) so expansion memory cards can shadow onboard ROM (`$0000–$7FFF`) and SRAM (`$8000–$FFFF`), `EXT_BUS_GRANT` (Pin 24, derived from `BUSREQ_EXT` / `U12 Q4` + SBC `~{BUSACK}`), plus `CFG_Q5–Q7`.
4. **Decoded I/O Chip Selects (`U6`, 2 pins):** Exposes `~{EXP_CS0}` (`$10–$17`, `U6 Y2`) and `~{EXP_CS1}` (`$18–$1F`, `U6 Y3`), while `$20–$FF` (224 ports) remains exclusively reserved for expansion cards via `U6 /G2B = A5 + A6 + A7`.
5. **Omitted Lowest-Priority Signals:** UART auxiliary signals (`~{UART_OUT2}` used onboard for `D6` self-reset, `~{UART_OUT1}` used onboard for `D7` status LED, and `~{UART_DTR}`) and `U6 Y4–Y7` (`$20–$3F`) are omitted from `J5`.

#### 2.10.2 Reverse-Install Analysis (`P ↔ 51 - P`)
On a 2×25 odd/even header, rotating an unkeyed ribbon cable or expansion board 180° swaps every pin `P` with **`51 - P`** (`1 ↔ 50`, `2 ↔ 49`, …, `25 ↔ 26`).
- **Previous Pinout Vulnerability:** Pairing `A0–A15` against `CFG_Q4–Q7`, `~{EXP_CS0–1}`, `~{HALT}`, `~{M1}`, `~{WR}`, and `D0–D5` against `~{RD}`, `~{IORQ}`, `~{MREQ}`, `CPU_CLK` caused direct output-to-output contention across nearly the entire connector.
- **Revised Pinout Guarantee:** Every mirror pair `(P, 51 - P)` matches **Power ↔ Power**, **Address ↔ Address** (Out ↔ High-Z In), **Data ↔ Data** (Bidir ↔ Bidir, High-Z at idle), **Control Out ↔ Control Out** (Out ↔ High-Z In), **Control In ↔ Control In** (10 kΩ pull-up ↔ Open-Drain Out, ≤0.5 mA), and **74HCT CS/Config ↔ 74HCT CS/Config** (Out ↔ High-Z In on cheap socketed `74HCT138`/`74HCT273`). Expansion cards must treat `~{RESET}` as an input (or open-drain only).

#### 2.10.3 Detailed 50-Pin `J5` Pinout & Mirror Mapping

| Pin (`P`) | Signal | Dir (kilby / Card) | Group | Mirror Pin (`51-P`) | Mirror Signal | Reversed Contact Result |
| :---: | :--- | :---: | :--- | :---: | :--- | :--- |
| 1 | `A0` | OUT / IN | Address | 50 | `A15` | Out ↔ High-Z In (Safe) |
| 2 | `A1` | OUT / IN | Address | 49 | `A14` | Out ↔ High-Z In (Safe) |
| 3 | `A2` | OUT / IN | Address | 48 | `A13` | Out ↔ High-Z In (Safe) |
| 4 | `A3` | OUT / IN | Address | 47 | `A12` | Out ↔ High-Z In (Safe) |
| 5 | `A4` | OUT / IN | Address | 46 | `A11` | Out ↔ High-Z In (Safe) |
| 6 | `A5` | OUT / IN | Address | 45 | `A10` | Out ↔ High-Z In (Safe) |
| 7 | `A6` | OUT / IN | Address | 44 | `A9` | Out ↔ High-Z In (Safe) |
| 8 | `A7` | OUT / IN | Address | 43 | `A8` | Out ↔ High-Z In (Safe) |
| 9 | `D0` | BIDIR / BIDIR | Data | 42 | `D7` | Bidir ↔ Bidir (Hi-Z at idle) |
| 10 | `D1` | BIDIR / BIDIR | Data | 41 | `D6` | Bidir ↔ Bidir (Hi-Z at idle) |
| 11 | `D2` | BIDIR / BIDIR | Data | 40 | `D5` | Bidir ↔ Bidir (Hi-Z at idle) |
| 12 | `D3` | BIDIR / BIDIR | Data | 39 | `D4` | Bidir ↔ Bidir (Hi-Z at idle) |
| 13 | `~{MREQ}` | OUT / IN | Control | 38 | `~{IORQ}` | Out ↔ High-Z In (Safe) |
| 14 | `~{RD}` | OUT / IN | Control | 37 | `~{WR}` | Out ↔ High-Z In (Safe) |
| 15 | `~{M1}` | OUT / IN | Control | 36 | `~{RFSH}` | Out ↔ High-Z In (Safe) |
| 16 | `~{HALT}` | OUT / IN | Control | 35 | `CPU_CLK` | Out ↔ High-Z In (Safe) |
| **17** | **`+5V`** | **PWR / PWR** | **Power** | **34** | **`+5V`** | **`+5V ↔ +5V` (Safe)** |
| **18** | **`GND`** | **PWR / PWR** | **Power** | **33** | **`GND`** | **`GND ↔ GND` (Safe)** |
| 19 | `~{BUSACK}` | OUT / IN | Control | 32 | `~{RESET}` | Out ↔ High-Z In (Safe) |
| 20 | `~{INT}` | IN (10k PU) / OUT | Control | 31 | `~{NMI}` | 10kΩ PU In ↔ Out (Safe) |
| 21 | `~{WAIT}` | IN (10k PU) / OUT | Control | 30 | `~{BUSREQ}` | 10kΩ PU In ↔ Out (Safe) |
| 22 | `CFG_Q0` (`ROM_DIS`) | OUT (`U12`) / IN | Config Latch | 29 | `CFG_Q1` (`RAM_DIS`) | Out ↔ High-Z In (`74HCT273`, Safe) |
| 23 | `~{EXP_CS0}` | OUT (`U6 Y2`) / IN | Decode | 28 | `~{EXP_CS1}` | Out ↔ High-Z In (`74HCT138`, Safe) |
| 24 | `EXT_BUS_GRANT` | OUT (`U3` / `U14D`) / IN | Bus Interlock | 27 | `CFG_Q7` | Out ↔ High-Z In (`74HCT14` / `74HCT273`, Safe) |
| 25 | `CFG_Q5` | OUT (`U12`) / IN | Config Latch | 26 | `CFG_Q6` | Out ↔ High-Z In (`74HCT273`, Safe) |
| 26 | `CFG_Q6` | OUT (`U12`) / IN | Config Latch | 25 | `CFG_Q5` | Out ↔ High-Z In (`74HCT273`, Safe) |
| 27 | `CFG_Q7` | OUT (`U12`) / IN | Config Latch | 24 | `EXT_BUS_GRANT` | Out ↔ High-Z In (`74HCT273` / `74HCT14`, Safe) |
| 28 | `~{EXP_CS1}` | OUT (`U6 Y3`) / IN | Decode | 23 | `~{EXP_CS0}` | Out ↔ High-Z In (`74HCT138`, Safe) |
| 29 | `CFG_Q1` (`RAM_DIS`) | OUT (`U12`) / IN | Config Latch | 22 | `CFG_Q0` (`ROM_DIS`) | Out ↔ High-Z In (`74HCT273`, Safe) |
| 30 | `~{BUSREQ}` | IN (1k PU / OC `Q1`) / OUT | Control | 21 | `~{WAIT}` | 1kΩ PU In ↔ Out (Safe) |
| 31 | `~{NMI}` | IN (10k PU) / OUT | Control | 20 | `~{INT}` | 10kΩ PU In ↔ Out (Safe) |
| 32 | `~{RESET}` | OUT (OD) / IN | Control | 19 | `~{BUSACK}` | Out ↔ High-Z In (Safe) |
| **33** | **`GND`** | **PWR / PWR** | **Power** | **18** | **`GND`** | **`GND ↔ GND` (Safe)** |
| **34** | **`+5V`** | **PWR / PWR** | **Power** | **17** | **`+5V`** | **`+5V ↔ +5V` (Safe)** |
| 35 | `CPU_CLK` | OUT / IN | Control | 16 | `~{HALT}` | Out ↔ High-Z In (Safe) |
| 36 | `~{RFSH}` | OUT / IN | Control | 15 | `~{M1}` | Out ↔ High-Z In (Safe) |
| 37 | `~{WR}` | OUT / IN | Control | 14 | `~{RD}` | Out ↔ High-Z In (Safe) |
| 38 | `~{IORQ}` | OUT / IN | Control | 13 | `~{MREQ}` | Out ↔ High-Z In (Safe) |
| 39 | `D4` | BIDIR / BIDIR | Data | 12 | `D3` | Bidir ↔ Bidir (Hi-Z at idle) |
| 40 | `D5` | BIDIR / BIDIR | Data | 11 | `D2` | Bidir ↔ Bidir (Hi-Z at idle) |
| 41 | `D6` | BIDIR / BIDIR | Data | 10 | `D1` | Bidir ↔ Bidir (Hi-Z at idle) |
| 42 | `D7` | BIDIR / BIDIR | Data | 9 | `D0` | Bidir ↔ Bidir (Hi-Z at idle) |
| 43 | `A8` | OUT / IN | Address | 8 | `A7` | Out ↔ High-Z In (Safe) |
| 44 | `A9` | OUT / IN | Address | 7 | `A6` | Out ↔ High-Z In (Safe) |
| 45 | `A10` | OUT / IN | Address | 6 | `A5` | Out ↔ High-Z In (Safe) |
| 46 | `A11` | OUT / IN | Address | 5 | `A4` | Out ↔ High-Z In (Safe) |
| 47 | `A12` | OUT / IN | Address | 4 | `A3` | Out ↔ High-Z In (Safe) |
| 48 | `A13` | OUT / IN | Address | 3 | `A2` | Out ↔ High-Z In (Safe) |
| 49 | `A14` | OUT / IN | Address | 2 | `A1` | Out ↔ High-Z In (Safe) |
| 50 | `A15` | OUT / IN | Address | 1 | `A0` | Out ↔ High-Z In (Safe) |

#### 2.10.4 Shared / Wire-OR Bus Signals (External Board Design Rules)
Expansion boards connecting to `J5` **must** treat the following active-low shared control lines as **open-collector / open-drain only** (never drive them with totem-pole / push-pull outputs) so multiple devices can share the bus without driver contention:

| Signal | `J5` Pin | Onboard Pull-Up | Onboard Driver | External Card Requirement |
| :--- | :---: | :--- | :--- | :--- |
| `~{INT}` | 20 | `10 kΩ` (`RN1`) | Open-collector NPN (`Q2` `2N3904`) | **Open-collector / open-drain only** (wire-OR) |
| `~{BUSREQ}` | 30 | `1.0 kΩ` (`R6`) | Open-collector NPN (`Q1` `2N3904`) | **Open-collector / open-drain only** (wire-OR) |
| `~{RESET}` | 32 | Internal `~5 kΩ` (`U2`) | Open-drain (`U2` `DS1813-5+`), `SW2`, `D6` (`1N5819`) | **Input or open-drain only** (never drive HIGH) |
| `~{WAIT}` | 21 | `10 kΩ` (`RN1`) | None (pull-up only) | **Open-collector / open-drain only** (wire-OR) |
| `~{NMI}` | 31 | `10 kΩ` (`RN1`) | None (pull-up only) | **Open-collector / open-drain only** (wire-OR) |

### 2.11 External Z80 CPU Bus Arbitration & Interlock (`BUS_Z80.md`)
- **Purpose:** Allows an external Z80 CPU on the `J5` expansion bus to share the common address/data/control bus with the onboard Z80 CPU (`U4`) using `~{BUSREQ}`/`~{BUSACK}` interlock logic under `U12` configuration latch control, guaranteeing that **only one CPU is active at any time** with zero bus contention.
- **`RN1` & Open-Collector `~{BUSREQ}` Driver (`Q1`):**
  - Disconnect `RN1` 10 kΩ pull-up resistor from SBC Z80 CPU `~{BUSREQ}` (`U4` Pin 25); mark `RN1` Pins 4 and 5 `no_connect`.
  - Add `Q1` (`2N3904` NPN, TO-92) as an open-collector inverter driving SBC `~{BUSREQ}`:
    - Rename `U12` `CFG_Q4` to **`BUSREQ_EXT`** (active-HIGH).
    - `R5` (`10 kΩ` 1/4W axial) connects `U12` `BUSREQ_EXT` to `Q1` base.
    - `C25` (`100 pF` ceramic) connects from `Q1` base to `GND` (providing RC turn-off delay during handover back to the SBC CPU).
    - `R6` (`1.0 kΩ` 1/4W axial) pulls `Q1` collector up to `+5V` (`VCC`), and `Q1` collector connects to SBC Z80 CPU `~{BUSREQ}` (defaulting HIGH at reset).
- **Interlock & `EXT_BUS_GRANT` Generation (`U3` + `U14D`):**
  - Invert `BUSREQ_EXT` (`U12 Q4`) through a spare `U3` (`74HCT14`) inverter to form `~{BUSREQ_EXT}`.
  - OR `~{BUSREQ_EXT}` with SBC `~{BUSACK}` inside `U14D` (`74HCT32`), then invert the `U14D` output through a second spare `U3` inverter to produce **`EXT_BUS_GRANT` = `BUSREQ_EXT AND NOT(~{BUSACK})`** on `J5` Pin 24 (active-HIGH grant / connected to the external Z80 CPU's local `~{BUSREQ}` pin).
  - *(3 of 6 inverters in `U3` are now used: `RESET_HIGH`, `~{BUSREQ_EXT}`, `EXT_BUS_GRANT`; remaining 3 spare `U3` inverter inputs are tied to `GND`.)*
- **Operational Handover Sequence:**
  1. **System Reset (`~{RESET}` = LOW):** `U12` clears `BUSREQ_EXT = 0` (LOW). `Q1` is OFF so SBC `~{BUSREQ}` is HIGH (SBC Z80 active), and `EXT_BUS_GRANT` is LOW so the external Z80 CPU is held in High-Z (`~{BUSREQ} = 0`).
  2. **SBC $\to$ External Z80 (`OUT ($0C), A` with `D4 = 1`):** `BUSREQ_EXT` goes HIGH, turning `Q1` ON and pulling SBC `~{BUSREQ}` LOW. Once the SBC Z80 finishes its current machine cycle, it tri-states its buses and asserts `~{BUSACK}` LOW, causing `EXT_BUS_GRANT` to go HIGH and enabling the external Z80 CPU.
  3. **External $\to$ SBC Z80 (`OUT ($0C), A` with `D4 = 0`):** `BUSREQ_EXT` goes LOW, immediately driving `EXT_BUS_GRANT` LOW (placing the external Z80 into High-Z) while `R5`/`C25` briefly delays `Q1` turn-off so SBC `~{BUSREQ}` rises cleanly after the external Z80 releases the bus.
  4. **Firmware Best Practice (External Z80):** Execute a `HALT` instruction immediately after `OUT ($0C), A` (`D4 = 0`) so the external Z80 executes zero memory/I/O cycles while waiting for `EXT_BUS_GRANT` (`~{BUSREQ}`) to go LOW.

---

## 3. Schematic & PCB Drafting Standards (Strict Zero-Overlap & Installed-Readability)

### 3.1 Schematic Capture Standards
- **Zero Symbol & Text Overlap:** Absolute prohibition on overlapping schematic symbols, text labels, pin designators, pin names, or junction dots.
- **100% Explicit Net Labeling:** Every net must be explicitly labeled using **KiCad active-low overline syntax** where applicable (e.g., `A0`–`A15`, `D0`–`D7`, `~{RD}`, `~{WR}`, `~{MREQ}`, `~{IORQ}`, `~{M1}`, `~{CFG_WR}`, `~{UART_OUT2}`, etc.).
- **Unambiguous Wiring & Busses:** No 4-way cross-junctions with connection dots; use distinct, staggered 3-way T-junctions only.

### 3.2 PCB Layout & Silkscreen Visibility Standards ("Installed Readability")
- **Zero Footprint & Text Overlap:** Absolute prohibition on overlapping footprints, silkscreen text, pads, or silkscreen artwork on the PCB.
- **Installed Readability Mandate:** Reference designators, component values, Pin 1 dots, power polarity (`+`/`-`), jumper options (`WP`/`WE`, `VCC`/`GND`, `27C`/`28C`), switch states (`ON`/`OFF`), and `J5` corner pin labels must be positioned on `F.Silk` **outside component/socket outlines**.
- Minimum silkscreen text height: **1.000 mm**, line width: **0.150 mm**.

### 3.3 Multi-Unit Component Placement (Logic Gates, Op-Amps, Dual/Quad Packages)
* **Vertical Stacking Only:** When placing multiple units of the same reference designator (e.g., U1A, U1B, U1C, U1D for 74xx logic or multi-channel op-amps), always stack them in a **single vertical column** (identical X-coordinate) rather than a horizontal row.
* **Rationale:** Logic symbols have inputs on the left and outputs on the right, meaning net labels extend horizontally. Stacking units vertically isolates each unit's horizontal label plane and prevents text overlap without wasting horizontal canvas space.
* **Vertical Pitch:** Space consecutive units vertically by at least **15.24 mm (600 mils)** to **20.32 mm (800 mils)** center-to-center (adjust based on gate height) so that Reference Designators (`U1A`), Unit Values (`74LS32`), and adjacent pin labels have clear vertical separation.
* **Power Unit Placement:** Place the dedicated power unit (e.g., `U1E` or `U1G` containing VCC/GND) either at the very bottom of the vertical stack or grouped in a dedicated decoupling/power section at the top-left of the schematic sheet.
* **Pin Stub & Label Clearance:** Extend horizontal wire stubs by at least **5.08 mm (200 mils)** from pins before attaching net labels to prevent labels from overlapping the component body or pin numbers.

### 3.4 Vertically-Pinned Component Arrays (Decoupling Caps, Test Points, Pull-Ups)
* **Horizontal Row Placement:** When grouping multiple components whose pins orient vertically (top/bottom)—such as decoupling/bypass capacitors, pull-up/pull-down resistors, or test points—always arrange them in a **single horizontal row** (identical Y-coordinate) rather than a vertical stack.
* **Rationale:** Because pins, power symbols (`VCC`/`GND`), and net labels extend vertically above and below these parts, placing them side-by-side isolates their vertical text lanes, prevents label collisions, and forms a compact rectangular block.
* **Horizontal Pitch:** Space consecutive components horizontally by at least **10.16 mm (400 mils)** to **12.70 mm (500 mils)** center-to-center so adjacent reference designators (`C1`, `C2`), component values (`100nF`), and vertical net labels have clear horizontal separation.
* **Alignment & Power Rails:** Align all top pins to a shared Y-coordinate (connecting to a single horizontal `VCC` bus wire) and all bottom pins to a shared Y-coordinate (connecting to a single horizontal `GND` bus wire) rather than placing redundant individual power symbols on every component.
* **Row Wrapping:** If an array exceeds **8 to 10 components**, wrap to a second horizontal row spaced at least **20.32 mm (800 mils)** vertically below the first row to maintain a balanced rectangular footprint.

### 3.5 Schematic Layout, Grid & Spatial Integrity Standards
To prevent symbol overlaps, text collisions, off-grid pin misalignment, and sheet-boundary exceedances during clean-slate KiCad 10 schematic generation, all schematic sheets must strictly adhere to the following binding spatial architecture rules:

1. **Strict 2.54 mm (100 mil) Coordinate Grid:**
   - All schematic symbols, power symbols (`+5V`, `GND`), hierarchical pins/labels, net labels, junction dots, and wire endpoints must be placed strictly on multiples of **2.54 mm (100 mils)**.
   - **1.27 mm (50 mils)** is permitted *only* for fine Reference Designator or Value text field adjustments when needed to clear adjacent pins or labels.
   - Arbitrary decimal coordinates (e.g., `100.0`, `105.0`) that drift off the KiCad pin grid and cause misaligned connections or diagonal wire jogs are **strictly prohibited**.

2. **Safe Sheet Margins & Title-Block Exclusion Zone (A3 Standard):**
   - **Target Sheet Size:** **A3 (420.00 mm × 297.00 mm)**, matching Section 2.0 and Section 4.
   - **Minimum Sheet Margin:** Enforce a hard **15.24 mm (600 mil)** minimum margin inside all four sheet borders (`X_min = 15.24 mm`, `Y_min = 15.24 mm`, `X_max_raw = 404.76 mm`, `Y_max_raw = 281.76 mm`) so no symbol, label, or wire touches or crosses the drawing frame. Snapped inward to the 2.54 mm grid, the usable drawing area is **`(15.24, 15.24)` to `(403.86, 279.40)` mm**.
   - **Title-Block Exclusion Zone:** Reserve at least **120 mm × 45 mm** in the bottom-right corner where **zero** components, labels, or wires may be placed. Snapped inward to the 2.54 mm grid, the exclusion zone is **`X >= 299.72 mm` AND `Y >= 251.46 mm`** (`(299.72, 251.46)` to `(420.00, 297.00)` mm, providing 120.28 mm × 45.54 mm clearance).

3. **Hierarchical Sheet Partitioning:**
   - Partition the design across the **7 hierarchical sub-sheets** defined in Section 2.0 (`01_Power_Clock` through `07_Expansion_Bus`) plus the top-level sheet (`kilby-core-z-v1-0.kicad_sch` with hierarchical sheet blocks and `H1`–`H4` mounting holes), rather than crowding the SBC onto a single dense sheet.
   - Cap component density per sub-sheet so every functional block retains generous whitespace for labels, decoupling capacitors, and test points.

4. **Zone-Based Bounding Boxes & Minimum Clearance:**
   - Every functional circuit block on a sheet must be assigned an explicit, non-overlapping `(X_min, Y_min)` to `(X_max, Y_max)` coordinate zone prior to component placement.
   - Enforce at least **15.24 mm (600 mils)** of open clearance between adjacent component groups, accounting for external pin stubs, Reference Designators, Value text, and Net Labels—not just symbol body outlines.

5. **Short Wire Stubs & Net Labels (No Long Cross-Sheet Wires):**
   - Routing long point-to-point wires across functional blocks is **prohibited**.
   - Connect buses and inter-block signals using short **5.08 mm to 7.62 mm (200–300 mil)** wire stubs terminated with clearly oriented Net Labels or Hierarchical Labels so wires never cross over unrelated symbols or text.

6. **Mandatory Post-Generation Spatial & ERC Verification Loop:**
   - **Stage 1 — Spatial & Visual Verification:** Using the KiCad 10 MCP (`mixelpixx`), run automated spatial/coordinate checks (verifying 2.54 mm grid alignment, bounding-box separation, and A3 sheet/title-block bounds) and export schematic SVGs/renders for visual inspection.
   - **Stage 2 — Electrical Rules Check (ERC):** Run KiCad 10 ERC (`run_erc`) across the entire hierarchy and resolve **all** errors and warnings before advancing to PCB layout.



---

## 4. Physical Layout Zones, Edge Overhangs & Metric Routing Rules

```
+-------------------------------------------------------------------------------+
| [H1]                                                                  [H2]    |
| [J1 Barrel] [LM7805 + HS1]                             [6-Pin TTL J4]  --->   |
| [SW1]                                                                         |
| [D3 LED]                Z80 CPU (U4)    ROM (U7)       [26-Pin GPIO J2] --->  |
| [SW2 Reset] [DS1813]    82C55 (U9)      SRAM (U8)                             |
| [74HCT14]               16C550 (U10)    74HCT273 (U12) [DE-9 RS-232 J3] --->  |
| [X1 4MHz] [X2 1.84MHz]  74HCT139/32     74HCT138/MAX232                       |
| [H3] [J5 50-Pin Expansion Hood/Pins Overhang Bottom]                     [H4] |
+-------------------------------------------------------------------------------+
       \___________________  _______________________/
                           \/  (Extends past Y=100mm)
```

- **Board Outline (`Edge.Cuts`):** Standard Eurocard **160.000 mm (Width) × 100.000 mm (Height)** using **board-relative coordinates `(0.0, 0.0)` to `(160.0, 100.0)`** for all placement/overhang specifications, centered at **`X = 200.0 mm, Y = 150.0 mm`** on the KiCad A3 drawing sheet (sheet corners `(120.0, 100.0)` to `(280.0, 200.0)`), completely clear of the lower-right title/data block and sheet boundaries.
- **Placement Coordinate Policy (Unlocked):** Exact `(X, Y)` component placement coordinates are intentionally **not locked** prior to schematic capture and interactive KiCad routing. Placement must satisfy the zone, clearance, overhang, and grid constraints below:
  - **Grid Alignment:** Footprint pins aligned to **2.540 mm / 1.270 mm** metric grid with non-overlapping footprints and routing corridors between ICs.
  - **Component Orientation:** All DIP ICs, sockets, and axial/discrete parts oriented horizontally (Pin 1 to the left) with left-to-right silkscreen text (exception: the right-edge `J4`/`J3` exclusive-serial warning runs vertically along the connector corridor so it stays clear of `U7`).
  - **Desk Mounting:** 4 corner **3.200 mm** mounting holes (`H1`–`H4`) with **6.500 mm** keep-outs for M3 standoffs.
  - **Top-Left Power & Thermal Zone:** `J1` barrel jack at top-left, `SW1` immediately adjacent below `J1`, and horizontal `LM7805` (`U1`, `Package_TO_SOT_THT:TO-220-3_Horizontal_TabDown`) + `HS1` (`Mechanical:Heatsink`, `Heatsink:Heatsink_AAVID_TV5G_TO220_Horizontal` courtyard/silkscreen footprint aligned horizontally on `U1`) tucked near the top-left corner away from operator reach near I/O ports.
  - **Right-Edge Connector Overhang (`J4`, `J2`, `J3`):** All three right-edge connectors are horizontal right-angle parts positioned with their solder pads inside the board while their plastic hoods, shells, and external mating pins **extend past the board-relative `X = 160.0 mm` right PCB boundary**.
  - **Bottom-Edge Connector Overhang (`J5`):** Positioned as far left along the bottom PCB edge as possible without overlapping the lower-left M3 mounting hole (`H3` and its `6.500 mm` keep-out), with its solder pads inside the board and its **shrouded hood and external mating pins extending past the board-relative `Y = 100.0 mm` bottom PCB boundary**.
- **PCB Routing & Net Classes (For FreeRouting & KiCad — All Metric):**
  - **Signal Net Trace Width:** **0.2000 mm**
  - **Power Net Trace Width:** **0.5000 mm**
  - **Clearance (Trace-to-Trace, Trace-to-Pad):** **0.1270 mm** (JLCPCB 5-mil 2-layer minimum)
  - **Via Size:** **0.800 mm Pad Diameter / 0.400 mm Drill Diameter**
  - **Component Through-Hole Annular Rings:** **$\ge 0.500$ mm** for novice soldering durability
  - **Copper Pours:** Solid `GND` pours on `F.Cu` and `B.Cu` after FreeRouting completes.

---

## 5. Fabrication & EDA Toolchain Specifications

### 5.1 EDA & Autorouting Workflow (Clean-Slate MCP-Driven Toolchain)
- **Clean-Slate KiCad 10 Rebuild Policy:** Because legacy KiCad 9 and Freerouting 2.5.0 files exhibited symbol/text overlaps, sheet-boundary exceedances, and library incompatibilities, no legacy `.kicad_sch` or `.kicad_pcb` files are migrated or patched. All schematics and PCB layouts are generated from scratch in **KiCad 10 (10.0.8)** from the verified Markdown specifications (`DESIGN_DECISIONS.md` and `COMPONENTS.md`).
- **Standardized Toolchain Architecture:**
  - **IDE / Agent Environment:** **Antigravity**
  - **EDA Suite:** **KiCad 10 (10.0.8)** on Debian Linux 13 (amd64, Flatpak) configured exclusively with Metric (mm) settings, driven via **KiCad 10 MCP (`mixelpixx`)**.
  - **Autorouter:** **Freerouting 2.6.0** driven via **Freerouting MCP** (`kilby-core-z-v1-0.dsn` $\to$ `kilby-core-z-v1-0.ses` $\to$ KiCad import + `GND` pours + DRC).
  - **Why MCP-Native Generation:** Generating schematics and PCBs directly through `mixelpixx` KiCad 10 MCP enforces the 2.54 mm grid, non-overlapping bounding boxes, A3 margins, and verified KiCad 10 library identifiers programmatically on the first pass, followed by automated spatial/ERC verification (`run_erc`) before PCB layout.
- **Symbol & Footprint Library Policy:**
  - **100% Built-in KiCad 10 Symbols:** Every active IC (including `U4` `CPU:Z84C00xxP`, `U12` `74xx:74LS273`, `U13`/`U14` `74xx:74LS32`), connector (`J1`–`J5`), passive, power symbol (`power:+5V`, `power:GND`), and test point uses verified built-in KiCad 10 symbols.
  - **Documented Custom Footprint Exception (`SW1`):** `SW1` uses local footprint `kilby-core-z-v1-0:SW_Slide_Power_SPDT` (in `kilby-core-z-v1-0.pretty/`) for 4.70 mm terminal pitch, 1.85 mm drills, 2.80 mm pads, and external `ON`/`OFF` silkscreen legends.

### 5.2 JLCPCB Manufacturing Parameters (Metric)
- **Board Type:** Standard 2-Layer Rigid PCB, **160.000 mm × 100.000 mm**, FR-4 (TG130–140), **1.600 mm** thickness, **35 µm (1 oz)** copper, **Green** soldermask, **White** silkscreen (`F.Silkscreen` & `B.Silkscreen`), HASL finish.

---

## 6. Subsystem Assembly & Verification Flow (Nine-Lab Curriculum)
1. **Lab 1 — Power Supply, Protection & Indicator (45 min):** Assemble and verify the +5.0V linear power stage before soldering any logic IC sockets.
2. **Lab 2 — Reset Supervisor & Dual Oscillators (45 min):** Build the supervisory reset generator and independent 4.0000 MHz CPU / 1.8432 MHz UART clock sources.
3. **Lab 3 — CPU Core & Free-Run Verification (60 min):** Solder the Z80 DIP-40 socket and verify deterministic opcode fetching using the classic NOP free-run test.
4. **Lab 4 — Address Decoding & Memory Subsystem (60 min):** Assemble the 64KB memory map ($0000–$7FFF ROM, $8000–$FFFF RAM) and verify instruction execution from EEPROM.
5. **Lab 5 — Parallel I/O (82C55 PPI) (50 min):** Configure the 82C55 Programmable Peripheral Interface and drive external LEDs through the 26-pin horizontal box header.
6. **Lab 6 — Serial Communications (16C550 & MAX232) (60 min):** Bring up 115200 bps 8N1 serial console over either J4 (FTDI TTL) or J3 (DE-9 RS-232), then enable hardware interrupts via JP4.
7. **Lab 7 — Configuration Latch & Device Shadowing (50 min):** Verify that U12 (74HCT273) initializes all outputs to 0 on reset (enabling all onboard devices) and selectively disables ROM or I/O under Z80 program control.
8. **Lab 8 — 50-Pin Expansion Bus Interfacing (60 min):** Assemble the 50-pin horizontal hooded expansion connector (J5) and interface an external prototype card using spare decoded selects and latch outputs.
9. **Lab 9 — External Z80 CPU Bus Arbitration & Interlock (50 min):** Assemble the `Q1` (`2N3904`), `R5`, `R6`, `C25` open-collector `~{BUSREQ}` driver and `U3`/`U14D` `EXT_BUS_GRANT` interlock logic, and verify bidirectional bus handover between the onboard Z80 and an external Z80 CPU on `J5`.

---

## 7. Session Change Log
- **2026-11-19 (Session 1):** Initialized Kilby Computer System specification, Z80/82C55/16C550/ROM/SRAM architecture, metric Net Classes, `SW1` custom footprint, DTECH `DT-9008` & Qualtek `QAWA-24-12-US01` ecosystem, "Installed Readability" rules, and initial 6-lab BOM/schematic structure.
- **2026-11-21:** Confirmed Debian Linux 13 (amd64) host, added DTECH `DT-5002A` USB-to-RS232 cable, and cleared all schematic ERC errors/warnings.
- **2026-11-22:** Added `06_Parallel_IO.kicad_sch` (`U9`, `J2`, `JP3`), normalized KiCad 9 schematic/PCB S-expressions, and cleaned `kilby-core-z-v1-0.kicad_pcb` syntax errors.
- **2026-11-26 (TO_DO Integration & Specification Review):**
  - Added `07_Expansion_Bus.kicad_sch` and 50-pin odd/even horizontal hooded expansion connector `J5` with reversible outer `+5V`/`GND` pins (`1, 2, 49, 50`) and Pin 29 assigned to `/UART_OUT2`.
  - Added `U12` (`SN74HCT273N`) 8-bit configuration latch (`$10–$17`) and `U13` (`SN74HCT32N`) chip-select qualifier (`/ROM_CS`, `/RAM_CS`, `/PIO_CS`, `/SIO_CS`), clocked via unused `U5B` (`74HCT139`) + spare inverter in `U3` (`74HCT14`) with zero extra ICs.
  - Tied `U6` (`74HCT138`) `/G2B` to `A7` so onboard I/O decodes strictly within `$00–$7F`, reserving `$80–$FF` for `J5` expansion cards.
  - Updated layout zone & overhang rules: `J1`, `SW1`, and `LM7805` + `HS1` in top-left corner; `J4`, `J2`, `J3` overhanging past right edge (`X = 160.0 mm`); `J5` overhanging past bottom edge (`Y = 100.0 mm`); exact `(X, Y)` coordinates kept unlocked prior to routing.
  - Added Labs 7 and 8 to curriculum and fixed DIP socket total in `COMPONENTS.md` to **13 sockets**.
- **2026-11-27 (Pre-KiCad Consistency & Ambiguity Resolution):**
  - Updated PCB net classes to **0.2000 mm** signal trace width and **0.5000 mm** power trace width.
  - Changed `MAX232N` (`U11`) charge-pump capacitors (`C18–C21`) to **1.0 µF 50V** ceramic.
  - Simplified `U12` (`74HCT273`) clocking to connect `U5B 2Y0` (`~{CFG_WR}`) directly to `CLK` (latching on `/WR` rising edge without `U3` inversion).
  - Confirmed `HS1` heatsink is mechanical-only (combined with `U1` on PCB), adopted board-relative coordinates `(0.0, 0.0)`–`(160.0, 100.0)` for edge overhang specs, standardized KiCad `~{SIGNAL}` net naming, updated `EXT_RS232` to `DTECH DT-5002B`, and updated `README.md` to note KiCad project files are pending generation.
- **2026-11-28 (Reverse-Safe 50-Pin Expansion Bus Redesign):**
  - Re-architected `J5` (`07_Expansion_Bus`) using 180° mirror symmetry (`P ↔ 51 - P`) so reverse insertion on a powered backplane connects Power↔Power, Address↔Address, Data↔Data, Control Out↔Control Out, Control In↔Control In, and 74HCT↔74HCT with zero output-to-output contention.
  - Moved symmetric `+5V`/`GND` pairs to mid-connector pins `(17, 18)` ↔ `(34, 33)` to minimize ground return distance.
  - Prioritized CPU > Configuration > Chip Select > UART: sacrificed UART spare pins (`~{UART_OUT2}`, `~{UART_DTR}`, `~{UART_OUT1}`) to add `~{RFSH}` (100% Z80 CPU coverage) plus `CFG_Q0` (`ROM_DIS`) and `CFG_Q1` (`RAM_DIS`) for memory shadowing expansion, alongside `CFG_Q4–Q7` and `~{EXP_CS0–1}`.
- **2026-11-29 (I/O Range Restriction `$00–$3F` via `U14`):**
  - Added second `SN74HCT32N` (`U14`, DIP-14 socketed + `C24` 100 nF bypass, bringing total DIP sockets to **14**) with `U14A` driving `U6 /G2B = A6 + A7` (`A6 OR A7`), limiting onboard I/O strictly to `$00–$3F` (no `A6` mirroring) and reserving `$40–$FF` (192 ports) for `J5` expansion cards. Unused `U14B–U14D` inputs tied to `GND`.
- **2026-11-30 (`CONFIG_LATCH.md` Integration & `$00–$1F` Compact I/O Decode):**
  - Compacted all onboard SBC I/O into `$00–$0F` (16 ports): `U6 Y0` (`$00–$07`) = `16C550` UART, `U6 Y1` (`$08–$0F`) sub-decoded via `U5B` (`74HCT139`) into `2Y0` (`$08–$0B`) = `82C55` PPI and `2Y1` (`$0C–$0F`) = `U12` Config Latch.
  - Restricted `U6` (`C = GND`) to `$00–$1F` via `D4, D5` (`1N5819`) + `R4` (`10 kΩ` pull-down) wired-OR on `U6` Pin 5 (`/G2B = A5 + A6 + A7`), moving `~{EXP_CS0}` to `U6 Y2` (`$10–$17`) and `~{EXP_CS1}` to `U6 Y3` (`$18–$1F`), and reserving `$20–$FF` (224 ports) for `J5`.
  - Moved `U12` clock generation to `U14B` (`~{CFG_WR} = ~{CFG_CS} OR ~{WR}`) + `U14C` (`CFG_CLK = ~{CFG_WR} OR CFG_Q5`) so `CFG_Q5 = 1` locks `U12` until hardware `~{RESET}`.
- **2026-12-01 (`BUS_Z80.md` Integration — External Z80 Bus Arbitration Interlock & Lab 9):**
  - Disconnected `RN1` 10 kΩ pull-up from SBC Z80 `~{BUSREQ}` (marking `RN1` Pins 4–5 `no_connect`) and added open-collector inverter `Q1` (`2N3904` TO-92) with `R5` (`10 kΩ` base resistor), `C25` (`100 pF` base-to-GND), and `R6` (`1.0 kΩ` collector pull-up to `+5V`).
  - Renamed `U12 CFG_Q4` to `BUSREQ_EXT`, inverted it via a spare `U3` (`74HCT14`) gate to `~{BUSREQ_EXT}`, ORed with SBC `~{BUSACK}` in `U14D` (`74HCT32`), and inverted via a second spare `U3` gate to drive `EXT_BUS_GRANT` on `J5` Pin 24.
  - Added **Lab 9 (External Z80 CPU Bus Arbitration & Interlock)** to the curriculum and documented the `HALT` firmware best practice for handover back to the SBC Z80.
  - Updated `J5` bottom-edge placement from bottom-center to as far left as possible without overlapping the lower-left mounting hole (`H3` and its `6.500 mm` keep-out).
- **2026-12-01 (UART Self-Reset Capability):**
  - Connected `U10` (`TL16C550CN`) Pin 31 `~{UART_OUT2}` to `~{RESET}` via `D6` (`1N5819` Schottky protection diode: cathode to `~{UART_OUT2}`, anode to `~{RESET}`) to enable software-triggered hardware reset without contention against `U2`/`SW2`. (`~{UART_DTR}` and `~{UART_OUT1}` remain `no_connect`.)
- **2026-12-02 (UART `~{UART_OUT1}` Status LED):**
  - Connected `U10` (`TL16C550CN`) Pin 34 `~{UART_OUT1}` to a 3.0 mm red diffused status LED (`D7`, cathode to `~{UART_OUT1}`, anode through `R7` `1.0 kΩ` to `+5V`) for software-controllable status/heartbeat indication (`MCR` bit 2 = `1` turns `D7` ON). (`~{UART_DTR}` remains `no_connect`.)
- **2026-12-02 (Z80 CPU `~{HALT}` Status LED):**
  - Connected `U4` (`Z84C0004PEG`) Pin 18 `~{HALT}` to a 3.0 mm red diffused LED (`D8`, cathode to `~{HALT}`, anode through `R8` `1.0 kΩ` to `+5V`) to indicate CPU `HALT` state (`~{HALT}` LOW turns `D8` ON).
- **2026-12-03 (Horizontal `LM7805` + `HS1` Mounting):**
  - Converted `U1` (`LM7805`) footprint from `Package_TO_SOT_THT:TO-220-3_Vertical` to `Package_TO_SOT_THT:TO-220-3_Horizontal_TabDown` with `HS1` (`Aavid 577202B00000G`) mounted horizontally on `U1` (`Mechanical:Heatsink` + `Heatsink:Heatsink_AAVID_TV5G_TO220_Horizontal` courtyard/silkscreen footprint) for lower profile, mechanical rigidity, and guaranteed PCB keep-out clearance.

### 2.12 Schematic Layout, Linting & KiCad 9 Compatibility Technique
- **KiCad 9 Format Enforcement:** All `.kicad_sch` files are maintained at `(version 20250114)` and `(generator_version "9.0")` for full compatibility with KiCad 9.0.2 (`kicad-cli`).
- **Grid & Field Placement:** Components are snapped to the 1.27 mm schematic grid and verified with `lint_offgrid`, `lint_schematic_cosmetic`, and `suggest_schematic_declutter`. Reference and Value fields are auto-placed (`autoplace_schematic_fields`) across all 8 sheets (`kilby-core-z-v1-0.kicad_sch` and `01_`–`07_`) to prevent text/symbol collisions.
- **Visual & ERC Verification:** Rendered SVGs are exported via `kicad-cli sch export svg` and checked alongside `kicad-cli sch erc`.


---

## 8. Lessons Learned (KiCad 10 & Freerouting 2.6.0)
- **KiCad 10 Symbol Library Changes:** KiCad 10 removed `Z80CPU` from the built-in `CPU` library. Extracting `Z80CPU` into a project-local `kilby-core-z-v1-0.kicad_sym` registered in `sym-lib-table` (`kilby-core-z-v1-0:Z80CPU`) resolves `lib_symbol_issues` cleanly without external dependencies.
- **Flatpak `kicad-cli` Path Isolation:** When running `kicad-cli` via Flatpak, `/tmp` inside the sandbox is isolated from the host `/tmp`. Always write ERC reports, SVGs, and PDFs into the project workspace (e.g., `exports/`).
- **Title Block & Border Clearance:** Automated or scripted schematic generation can inadvertently place bottom-right logic gates (e.g., `U14B`/`U14D` on `03_Address_Decode`) inside the A4 title block or push sheet boxes (`04_Memory` on `kilby-core-z-v1-0.kicad_sch`) past the right border. Always run an SVG/PDF visual audit loop after generation.
- **Test Point & Multi-Unit Gate Spacing:** Test points (`TP1`–`TP13`) and multi-unit logic gates (`U3A`–`U3F`, `U13`, `U14`) require explicit `Reference`/`Value` property offsets and generous spacing on a 1.27 mm (50 mil) grid to avoid overlapping net labels and symbol bodies.
- **Freerouting 2.6.0 & `mixelpixx` KiCad MCP:** Both the standalone Freerouting 2.6.0 MCP server and `mixelpixx` KiCad MCP (`check_freerouting` with Temurin Java 25 JRE at `/opt/temurin-25-jre/bin/java`) are verified ready for `.dsn` $\to$ `.ses` autorouting.
