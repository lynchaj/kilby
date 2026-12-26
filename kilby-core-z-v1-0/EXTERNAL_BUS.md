# Kilby Computer System — 50-Pin External Expansion Bus (`J5`) Specification

> **Applies To:** `kilby-core-z-v1-0` (Rev 1.8) and all compatible external expansion boards  
> **Connector:** 50-Pin (2×25) Odd/Even Horizontal Right-Angle Shrouded Box Header (`Connector_Generic:Conn_02x25_Odd_Even`, `Connector_IDC:IDC-Header_2x25_P2.54mm_Horizontal`, e.g., Würth `61205021721` / Amphenol `71600-050LF`)  
> **Power Budget:** `+5V` regulated (250 mA max combined external GPIO + expansion allocation)

---

## 1. Mechanical & Form Factor
- **Orientation:** Horizontal right-angle shrouded box header along the bottom PCB edge, positioned as far left as possible without overlapping the lower-left M3 mounting hole (`H3`, `6.500 mm` keep-out).
- **Overhang:** THT solder pads sit inside the bottom PCB margin while the shrouded hood and external mating pins extend past the board-relative `Y = 100.0 mm` bottom PCB boundary.

---

## 2. Reverse-Install Safety (`P ↔ 51 - P`)
On a 2×25 odd/even header, rotating an unkeyed ribbon cable or expansion board 180° swaps every pin `P` with **`51 - P`** (`1 ↔ 50`, `2 ↔ 49`, …, `25 ↔ 26`).
- **Mid-Connector Symmetric Power:** `+5V` and `GND` are placed at **`(17, 18)`** ↔ **`(34, 33)`** so 180° reversal maps `+5V ↔ +5V` and `GND ↔ GND` with zero power shorts, while keeping every signal pin within ≤8 columns (~20 mm) of a ground/power return.
- **Zero Output-to-Output Contention:** Every mirror pair `(P, 51 - P)` matches Power↔Power, Address↔Address (Out↔High-Z In), Data↔Data (Bidir↔Bidir, High-Z at idle), Control Out↔Control Out (Out↔High-Z In), Control In↔Control In (PU In↔Open-Collector Out), and 74HCT CS/Config↔74HCT CS/Config (Out↔High-Z In).

---

## 3. Shared / Wire-OR Bus Signals (External Board Design Rules)
Expansion boards connecting to `J5` **must** treat the following active-low shared control lines as **open-collector / open-drain only** (never drive them with totem-pole / push-pull outputs) so multiple devices can share the bus without driver contention:

| Signal | `J5` Pin | Onboard Pull-Up | Onboard Driver | External Card Requirement |
| :--- | :---: | :--- | :--- | :--- |
| `~{INT}` | 20 | `10 kΩ` (`RN1`) | Open-collector NPN (`Q2` `2N3904`) | **Open-collector / open-drain only** (wire-OR) |
| `~{BUSREQ}` | 30 | `1.0 kΩ` (`R6`) | Open-collector NPN (`Q1` `2N3904`) | **Open-collector / open-drain only** (wire-OR) |
| `~{RESET}` | 32 | Internal `~5 kΩ` (`U2`) | Open-drain (`U2` `DS1813-5+`), `SW2`, `D6` (`1N5819`) | **Input or open-drain only** (never drive HIGH) |
| `~{WAIT}` | 21 | `10 kΩ` (`RN1`) | None (pull-up only) | **Open-collector / open-drain only** (wire-OR) |
| `~{NMI}` | 31 | `10 kΩ` (`RN1`) | None (pull-up only) | **Open-collector / open-drain only** (wire-OR) |

---

## 4. I/O Port Allocation & Memory Shadowing
- **Onboard I/O (`$00–$1F`):** `$00–$07` UART (`U10`), `$08–$0B` PPI (`U9`), `$0C–$0F` Config Latch (`U12`), `$10–$17` **`~{EXP_CS0}`** (`J5` Pin 23), `$18–$1F` **`~{EXP_CS1}`** (`J5` Pin 28).
- **Expansion I/O (`$20–$FF`):** 224 I/O ports exclusively reserved for `J5` expansion boards (`U6 /G2B = A5 + A6 + A7`).
- **Memory Shadowing & Bus Arbitration:**
  - `CFG_Q0` (`ROM_DIS`, Pin 22) and `CFG_Q1` (`RAM_DIS`, Pin 29) indicate when onboard ROM (`$0000–$7FFF`) or SRAM (`$8000–$FFFF`) is disabled for external shadowing.
  - `EXT_BUS_GRANT` (Pin 24) is asserted HIGH (`BUSREQ_EXT AND NOT(~{BUSACK})`) when an external Z80 CPU on `J5` is granted the bus.

---

## 5. Complete 50-Pin `J5` Pinout & Mirror Mapping

| Pin (`P`) | Signal | Dir (SBC / Card) | Group | Mirror Pin (`51-P`) | Mirror Signal | Reversed Contact Result |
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
| 20 | `~{INT}` | IN (10k PU) / OC OUT | Control | 31 | `~{NMI}` | 10kΩ PU In ↔ OC Out (Safe) |
| 21 | `~{WAIT}` | IN (10k PU) / OC OUT | Control | 30 | `~{BUSREQ}` | 10kΩ PU In ↔ OC Out (Safe) |
| 22 | `CFG_Q0` (`ROM_DIS`) | OUT (`U12`) / IN | Config Latch | 29 | `CFG_Q1` (`RAM_DIS`) | Out ↔ High-Z In (Safe) |
| 23 | `~{EXP_CS0}` | OUT (`U6 Y2`) / IN | Decode | 28 | `~{EXP_CS1}` | Out ↔ High-Z In (Safe) |
| 24 | `EXT_BUS_GRANT` | OUT (`U3`/`U14D`) / IN | Bus Interlock | 27 | `CFG_Q7` | Out ↔ High-Z In (Safe) |
| 25 | `CFG_Q5` | OUT (`U12`) / IN | Config Latch | 26 | `CFG_Q6` | Out ↔ High-Z In (Safe) |
| 26 | `CFG_Q6` | OUT (`U12`) / IN | Config Latch | 25 | `CFG_Q5` | Out ↔ High-Z In (Safe) |
| 27 | `CFG_Q7` | OUT (`U12`) / IN | Config Latch | 24 | `EXT_BUS_GRANT` | Out ↔ High-Z In (Safe) |
| 28 | `~{EXP_CS1}` | OUT (`U6 Y3`) / IN | Decode | 23 | `~{EXP_CS0}` | Out ↔ High-Z In (Safe) |
| 29 | `CFG_Q1` (`RAM_DIS`) | OUT (`U12`) / IN | Config Latch | 22 | `CFG_Q0` (`ROM_DIS`) | Out ↔ High-Z In (Safe) |
| 30 | `~{BUSREQ}` | IN (1k PU / OC `Q1`) / OC OUT | Control | 21 | `~{WAIT}` | 1kΩ PU In ↔ OC Out (Safe) |
| 31 | `~{NMI}` | IN (10k PU) / OC OUT | Control | 20 | `~{INT}` | 10kΩ PU In ↔ OC Out (Safe) |
| 32 | `~{RESET}` | OUT (OD) / OD IN | Control | 19 | `~{BUSACK}` | Out ↔ High-Z In (Safe) |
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
