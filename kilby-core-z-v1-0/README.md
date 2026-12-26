# Kilby core-z-v1-0 Educational Computer System

> **Status:** KiCad 10 Schematic & PCB Implementation Active (Rev 1.8)  
> **Last Updated:** 2026-12-14  
> **License:** BSD 3-Clause License (`Copyright (c) 2026, lynchaj`)  
> **Repository:** https://github.com/lynchaj/kilby  
> **Interactive Workbench:** [Kilby Computer System Workbench](https://ais-pre-qody4clauubyaptepguhe3-443934758107.us-east1.run.app)  
> **Measurement Standard:** Strictly Metric (SI: mm / µm)

Kilby is an open, through-hole Computer system designed to teach computer fundamentals, digital logic, and microarchitecture to engineering and vocational students—assuming no prior soldering, digital logic, or assembly programming experience. Students assemble and verify the board progressively across **nine lab sessions**, moving from linear power bring-up and polled serial console I/O to interrupt-driven UART operation, dynamic memory/I/O shadowing via an 8-bit configuration latch, external hardware prototyping over a 50-pin expansion bus, and external Z80 CPU bus arbitration.

## Key Hardware & Toolchain Summary

* **CPU & Clocks:** Z80 CMOS CPU (`Z84C0004PEG`, DIP-40 socketed) with a 4.0000 MHz canned TTL CPU oscillator (`X1`), a 1.8432 MHz canned TTL UART oscillator (`X2`), and a 3.0 mm red `~{HALT}` indicator LED (`D8` + `R8` `1.0 kΩ` to `+5V`) on `U4` Pin 18.
* **Memory & Glue Logic:** Fixed 64 KB map (32 KB ROM at `$0000–$7FFF` via universal 28-pin socket supporting 27C256 EPROM or 28C256 EEPROM, and 32 KB SRAM at `$8000–$FFFF`), decoded with 74HCT glue logic (`U5` `SN74HCT139N` + `U6` `SN74HCT138N`).
* **I/O Address Partitioning (`U6` `/G2B = A5 + A6 + A7`, `U5B` Sub-Decode):** Onboard I/O decoding is compacted into **`$00–$0F`** (16 ports: `$00–$07` 16C550 UART, `$08–$0B` 82C55 PPI, `$0C–$0F` 74HCT273 Config Latch), with `U6` (`$00–$1F` via `D4, D5` + `R4` wired-OR and `U14A`) also providing `~{EXP_CS0}` (`$10–$17`) and `~{EXP_CS1}` (`$18–$1F`), cleanly reserving **`$20–$FF` (224 I/O ports)** exclusively for `J5` expansion cards.
* **Configuration Latch (`U12` + `U13` + `U14B/C`):** `SN74HCT273N` 8-bit write-only latch at I/O `$0C–$0F` clocked via `U14B` (`~{CFG_WR}`) and `U14C` (`CFG_CLK = ~{CFG_WR} OR CFG_Q5`) and cleared to `0x00` on `~{RESET}`. Its `Q0–Q3` outputs qualify onboard ROM, RAM, PPI, and UART chip selects via `SN74HCT32N` (`U13`) so all onboard devices default enabled after reset and can be selectively disabled under Z80 software control, `CFG_Q5` locks the latch until reset, `BUSREQ_EXT` (`Q4`) + `Q1`/`U3`/`U14D` arbitrate external Z80 bus handover (`EXT_BUS_GRANT` on `J5` Pin 24), and `CFG_Q0` (`ROM_DIS`), `CFG_Q1` (`RAM_DIS`), and `CFG_Q5–Q7` route to `J5`.
* **Parallel I/O:** `CP82C55A-5Z` PPI (DIP-40 socketed) at I/O `$08–$0B` wired to a 26-pin (2×13) horizontal 2.54 mm shrouded box header (`J2`, `JP3` selects `+5V` or `GND` on Pin 26).
* **Serial I/O:** `TL16C550CN` UART (DIP-40 socketed) at I/O `$00–$07` with a horizontal DE-9 male RS-232 port (`J3`, MAX232, 5-wire handshaking), a horizontal 6-pin 2.54 mm TTL header (`J4`, DTECH `DT-9008` FT232RL compatible), software self-reset from `~{UART_OUT2}` to `~{RESET}` via `D6` (`1N5819` Schottky protection diode), and a software-controllable 3.0 mm red status LED (`D7` + `R7` `1.0 kΩ` to `+5V`) on `~{UART_OUT1}`. *Connect either TTL (`J4`) or RS-232 (`J3`), never both simultaneously.*
* **50-Pin Reverse-Safe Expansion Bus (`J5`):** 50-pin (2×25) odd/even horizontal hooded expansion connector positioned as far left along the bottom PCB edge as possible without overlapping the lower-left mounting hole (`H3`), with the hood and external pins extending past the `Y = 100.0 mm` bottom PCB boundary. Uses 180° mirror symmetry (`P ↔ 51 - P`) with mid-connector `+5V`/`GND` pairs at `(17, 18)` ↔ `(34, 33)`, full 40-pin Z80 CPU coverage (including `~{RFSH}`), `CFG_Q0` (`ROM_DIS`), `CFG_Q1` (`RAM_DIS`), `EXT_BUS_GRANT` (Pin 24), `CFG_Q5–Q7`, and `~{EXP_CS0–1}` so reverse-insertion on a powered backplane causes zero output-to-output contention.
* **Power & Reset:** 9–15 VDC horizontal barrel jack (`J1`, top-left), SPDT 4A power slide switch (`SW1`, adjacent below `J1`), reverse Schottky protection (`D1`), horizontal `LM7805` + `HS1` heatsink positioned near the top-left corner for low profile and thermal safety, 3.0 mm green power LED (`D3`), `DS1813-5+` reset supervisor (`U2`), and `74HCT14` inverter (`U3`).
* **Form Factor & CAD:** 160.000 mm × 100.000 mm Eurocard (board-relative `(0.0, 0.0)` to `(160.0, 100.0)`, centered on the KiCad drawing sheet at `X=200.0 mm, Y=150.0 mm`), with right-edge overhangs past `X=160.0 mm` (`J4`/`J2`/`J3`) and bottom-edge overhang past `Y=100.0 mm` (`J5`). Designed in **KiCad 10 (10.0.8)** on **Debian Linux 13 (amd64)** with **Freerouting 2.6.0** (Specctra DSN / SES workflow via `mixelpixx` KiCad MCP & Freerouting MCP) for JLCPCB 2-layer fabrication.

## Repository Structure

* **Existing Specification & Library Files:**
  * [`DESIGN_DECISIONS.md`](DESIGN_DECISIONS.md) — Full hardware architecture, spatial/grid drafting rules, routing rules, and 9-lab curriculum.
  * [`EXTERNAL_BUS.md`](EXTERNAL_BUS.md) — Standalone 50-pin `J5` expansion bus specification (pinout, reverse-install safety, and shared/wire-OR signal rules) for external board designs.
  * [`COMPONENTS.md`](COMPONENTS.md) — Complete Bill of Materials grouped across Labs 1–9 with verified KiCad 10 symbol/footprint identifiers, schematic sheet assignments, and distributor codes.
  * `TO_DO.md` and `LICENSE` — Active task checklist and BSD 3-Clause License.
  * `kilby-core-z-v1-0.pretty/` — Local footprint library (including `SW_Slide_Power_SPDT.kicad_mod`).
* **Clean-Slate KiCad 10 Implementation Files *(generated via MCP)*:**
  * `kilby-core-z-v1-0.kicad_pro`, `kilby-core-z-v1-0.kicad_prl`, `sym-lib-table`, `fp-lib-table` — KiCad 10 project, local settings, and symbol/footprint library tables.
  * `kilby-core-z-v1-0.kicad_sch` and `01_*.kicad_sch` – `07_*.kicad_sch` — Hierarchical schematic sheets (including `07_Expansion_Bus.kicad_sch`).
  * `kilby-core-z-v1-0.kicad_pcb`, `kilby-core-z-v1-0-drc.rpt`, `BOM.csv` — 2-layer Eurocard PCB layout, DRC report, and exported BOM.

## Prerequisites, Toolchain & Workflow

* **Toolchain:** **Antigravity** + **KiCad 10 (10.0.8)** (via `mixelpixx` KiCad 10 MCP) + **Freerouting 2.6.0** (via Freerouting MCP) on Debian Linux 13 (amd64).
* **Clean-Slate MCP Workflow:**
  1. Open the interactive [Kilby Computer System Workbench](https://ais-pre-qody4clauubyaptepguhe3-443934758107.us-east1.run.app) to explore the PCB layout zones, 74HCT273 latch & I/O decode simulator, 50-pin expansion connector pinout, and 9-lab student guide.
  2. Review [`DESIGN_DECISIONS.md`](DESIGN_DECISIONS.md) and [`COMPONENTS.md`](COMPONENTS.md) for architecture constraints, 2.54 mm grid/spatial rules, and verified KiCad 10 library identifiers.
  3. Generate the hierarchical KiCad 10 schematic (`kilby-core-z-v1-0.kicad_sch` + `01_`–`07_`) from [`COMPONENTS.md`](COMPONENTS.md) and [`DESIGN_DECISIONS.md`](DESIGN_DECISIONS.md) via `mixelpixx` KiCad 10 MCP, then run automated spatial checks and KiCad 10 ERC (`run_erc`) until zero errors/warnings remain.
  4. Sync to PCB, place components, export Specctra DSN, autoroute via **Freerouting 2.6.0 MCP**, import SES, add `GND` copper pours, and run KiCad 10 DRC.
  5. Keep all project files and datasheets stored locally in `/home/lynchaj/Projects/kilby`.

## License

This project is licensed under the **BSD 3-Clause License** (`Copyright (c) 2026, lynchaj`). See [`LICENSE`](LICENSE) for full terms.
