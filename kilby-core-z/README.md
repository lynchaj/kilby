# Educational Single Board Computer (EduSBC)

> **Status:** Specification Complete & Reviewed (Rev 1.7) — Ready for KiCad 9 Schematic & PCB Implementation  
> **Last Updated:** 2026-12-02  
> **License:** BSD 3-Clause License (`Copyright (c) 2026, lynchaj`)  
> **Repository:** https://github.com/lynchaj/edu_sbc  
> **Interactive Workbench:** [EduSBC Workbench](https://ais-pre-qody4clauubyaptepguhe3-443934758107.us-east1.run.app)  
> **Measurement Standard:** Strictly Metric (SI: mm / µm)

EduSBC is an open, through-hole Single Board Computer designed to teach computer fundamentals, digital logic, and microarchitecture to engineering and vocational students—assuming no prior soldering, digital logic, or assembly programming experience. Students assemble and verify the board progressively across **nine lab sessions**, moving from linear power bring-up and polled serial console I/O to interrupt-driven UART operation, dynamic memory/I/O shadowing via an 8-bit configuration latch, external hardware prototyping over a 50-pin expansion bus, and external Z80 CPU bus arbitration.

## Key Hardware & Toolchain Summary

* **CPU & Clocks:** Z80 CMOS CPU (`Z84C0004PEG`, DIP-40 socketed) with a 4.0000 MHz canned TTL CPU oscillator (`X1`), a 1.8432 MHz canned TTL UART oscillator (`X2`), and a 3.0 mm red `~{HALT}` indicator LED (`D8` + `R8` `1.0 kΩ` to `+5V`) on `U4` Pin 18.
* **Memory & Glue Logic:** Fixed 64 KB map (32 KB ROM at `$0000–$7FFF` via universal 28-pin socket supporting 27C256 EPROM or 28C256 EEPROM, and 32 KB SRAM at `$8000–$FFFF`), decoded with 74HCT glue logic (`U5` `SN74HCT139N` + `U6` `SN74HCT138N`).
* **I/O Address Partitioning (`U6` `/G2B = A5 + A6 + A7`, `U5B` Sub-Decode):** Onboard I/O decoding is compacted into **`$00–$0F`** (16 ports: `$00–$07` 16C550 UART, `$08–$0B` 82C55 PPI, `$0C–$0F` 74HCT273 Config Latch), with `U6` (`$00–$1F` via `D4, D5` + `R4` wired-OR and `U14A`) also providing `~{EXP_CS0}` (`$10–$17`) and `~{EXP_CS1}` (`$18–$1F`), cleanly reserving **`$20–$FF` (224 I/O ports)** exclusively for `J5` expansion cards.
* **Configuration Latch (`U12` + `U13` + `U14B/C`):** `SN74HCT273N` 8-bit write-only latch at I/O `$0C–$0F` clocked via `U14B` (`~{CFG_WR}`) and `U14C` (`CFG_CLK = ~{CFG_WR} OR CFG_Q5`) and cleared to `0x00` on `~{RESET}`. Its `Q0–Q3` outputs qualify onboard ROM, RAM, PPI, and UART chip selects via `SN74HCT32N` (`U13`) so all onboard devices default enabled after reset and can be selectively disabled under Z80 software control, `CFG_Q5` locks the latch until reset, `BUSREQ_EXT` (`Q4`) + `Q1`/`U3`/`U14D` arbitrate external Z80 bus handover (`EXT_BUS_GRANT` on `J5` Pin 24), and `CFG_Q0` (`ROM_DIS`), `CFG_Q1` (`RAM_DIS`), and `CFG_Q5–Q7` route to `J5`.
* **Parallel I/O:** `CP82C55A-5Z` PPI (DIP-40 socketed) at I/O `$08–$0B` wired to a 26-pin (2×13) horizontal 2.54 mm shrouded box header (`J2`, `JP3` selects `+5V` or `GND` on Pin 26).
* **Serial I/O:** `TL16C550CN` UART (DIP-40 socketed) at I/O `$00–$07` with a horizontal DE-9 male RS-232 port (`J3`, MAX232, 5-wire handshaking), a horizontal 6-pin 2.54 mm TTL header (`J4`, DTECH `DT-9008` FT232RL compatible), software self-reset from `~{UART_OUT2}` to `~{RESET}` via `D6` (`1N5819` Schottky protection diode), and a software-controllable 3.0 mm red status LED (`D7` + `R7` `1.0 kΩ` to `+5V`) on `~{UART_OUT1}`. *Connect either TTL (`J4`) or RS-232 (`J3`), never both simultaneously.*
* **50-Pin Reverse-Safe Expansion Bus (`J5`):** 50-pin (2×25) odd/even horizontal hooded expansion connector positioned as far left along the bottom PCB edge as possible without overlapping the lower-left mounting hole (`H3`), with the hood and external pins extending past the `Y = 100.0 mm` bottom PCB boundary. Uses 180° mirror symmetry (`P ↔ 51 - P`) with mid-connector `+5V`/`GND` pairs at `(17, 18)` ↔ `(34, 33)`, full 40-pin Z80 CPU coverage (including `~{RFSH}`), `CFG_Q0` (`ROM_DIS`), `CFG_Q1` (`RAM_DIS`), `EXT_BUS_GRANT` (Pin 24), `CFG_Q5–Q7`, and `~{EXP_CS0–1}` so reverse-insertion on a powered backplane causes zero output-to-output contention.
* **Power & Reset:** 9–15 VDC horizontal barrel jack (`J1`, top-left), SPDT 4A power slide switch (`SW1`, adjacent below `J1`), reverse Schottky protection (`D1`), horizontal `LM7805` + `HS1` heatsink positioned near the top-left corner for low profile and thermal safety, 3.0 mm green power LED (`D3`), `DS1813-5+` reset supervisor (`U2`), and `74HCT14` inverter (`U3`).
* **Form Factor & CAD:** 160.000 mm × 100.000 mm Eurocard (board-relative `(0.0, 0.0)` to `(160.0, 100.0)`, centered on the KiCad drawing sheet at `X=200.0 mm, Y=150.0 mm`), with right-edge overhangs past `X=160.0 mm` (`J4`/`J2`/`J3`) and bottom-edge overhang past `Y=100.0 mm` (`J5`). Designed in **KiCad 9** on **Debian Linux 13 (amd64)** with **FreeRouting 2.5.0** (Specctra DSN / SES workflow) for JLCPCB 2-layer fabrication.

## Repository Structure

* **Existing Specification & Library Files:**
  * `DESIGN_DECISIONS.md` — Full hardware architecture, 50-pin expansion bus pinout, drafting/routing rules, zone guidelines, and 9-lab curriculum.
  * `COMPONENTS.md` — Complete Bill of Materials grouped across Labs 1–9 (with 14 DIP sockets and DigiKey/Mouser/Newark codes).
  * `TO_DO.md` and `LICENSE` — Active task checklist and BSD 3-Clause License.
  * `edu_sbc.pretty/` — Local footprint library (including `SW_Slide_Power_SPDT.kicad_mod`).
* **Planned KiCad 9 Implementation Files *(not yet generated)*:**
  * `edu_sbc.kicad_pro`, `edu_sbc.kicad_prl`, `fp-lib-table` — KiCad 9 project, local settings, and footprint library table.
  * `edu_sbc.kicad_sch` and `01_*.kicad_sch` – `07_*.kicad_sch` — Hierarchical schematic sheets (including `07_Expansion_Bus.kicad_sch`).
  * `edu_sbc.kicad_pcb`, `edu_sbc-drc.rpt`, `BOM.csv` — 2-layer Eurocard PCB layout, DRC report, and exported BOM.

## Getting Started & Workflow

1. Open the interactive [EduSBC Workbench](https://ais-pre-qody4clauubyaptepguhe3-443934758107.us-east1.run.app) to explore the PCB layout zones, 74HCT273 latch & I/O decode simulator, 50-pin expansion connector pinout, and 9-lab student guide.
2. Review `DESIGN_DECISIONS.md` for architecture constraints, metric design rules, and the nine-lab progressive assembly plan.
3. Check `TO_DO.md` for remaining local datasheet downloads, symbol/footprint verification, and KiCad/FreeRouting execution tasks.
4. Keep project files and datasheets stored locally in your working directory (default local workspace: `/home/lynchaj/Documents/edu_sbc`).

## License

This project is licensed under the **BSD 3-Clause License** (`Copyright (c) 2026, lynchaj`). See [`LICENSE`](LICENSE) for full terms.
