### kilby-core-z-v1-0 To Do List
- [x] Economize on token usage whenever possible and suggest improvements to increase token use efficiency. *(Use compact tabular specs and direct KiCad S-expression batch updates rather than verbose prose.)*
- [x] Update DESIGN_DECISIONS and COMPONENTS with any changes from TO_DO list actions.
- [x] Update DESIGN_DECISIONS with Project GitHub Repository: https://github.com/lynchaj/kilby
- [x] Start Google AI Studio project and upload file set.
- [x] Download datasheet for 50-pin horizontal box header `61205021721` (`732-5414-ND`, substituting for `61205020621`) and place in `Datasheets/` directory. *(`61205021721.pdf`, `TI_SN74HCT273.pdf`, `TI_SN74HCT32.pdf`, `Kingbright_WP7104ID_Red_LED.pdf`, and `onsemi_2N3904.pdf` are all present in `Datasheets/`.)*
- [x] Add additional labs for configuration latch (Lab 7), expansion connector (Lab 8), and external Z80 bus arbitration (Lab 9).
- [x] Implement `BUS_Z80.md` external Z80 CPU `~{BUSREQ}`/`~{BUSACK}` interlock (`Q1` `2N3904`, `R5`, `R6`, `C25`, `U3` inverters, `U14D`, `BUSREQ_EXT`, `EXT_BUS_GRANT` on `J5` Pin 24, `RN1` pins 4–5 NC).
- [ ] Utilize KiCAD MCP and FreeRouting MCP to extent possible during CAD generation and routing.

## Schematic
- [x] Use built-in KiCAD symbols whenever possible and request clarification for exceptions. *(All schematic symbols are built-in KiCad 9; zero custom symbol exceptions required.)*
- [x] Make DE-9 male / pins connector horizontal (`J3`).
- [x] Make all connectors horizontal when possible (`J1`, `J2`, `J3`, `J4`, `J5` all horizontal right-angle).
- [x] Add 8-bit latch IO device (`U12` `SN74HCT273N` at I/O `$0C–$0F`, `~{CLR}` tied to `~{RESET}`, clocked via `U14B` + `U14C` with `CFG_Q5` lock) such that upon reset `Q0–Q7 = 0`.
- [x] Use `U12` `Q0–Q3` to qualify chip selects for ROM, RAM, PPI (`$08–$0B`), and UART (`$00–$07`) via `U13`; use `U14A` + `D4, D5` + `R4` wired-OR to tie `U6 /G2B` to `A5 + A6 + A7` (`$00–$1F`, reserving `$20–$FF` for `J5`) and `U5B` to sub-decode `$08–$0F`.
- [x] The intent of configuration latch is to allow for on-board devices to be selectively disabled under CPU program control.
- [x] Add 50 pin odd/even horizontal hooded expansion connector as far left along bottom edge of board as possible clear of `H3` (`J5`) with relevant CPU data, address and control signal for external expansion.
- [x] Place symmetric `+5V` and `GND` pairs mid-connector at `(17, 18)` ↔ `(34, 33)` to minimize ground return distance while preserving 180° reverse-install safety (`P ↔ 51 - P`).
- [x] Assign remaining 46 expansion connector pins by priority (CPU > Configuration > Chip Select > UART): full 40-pin Z80 CPU bus (adding `~{RFSH}`), `CFG_Q0` (`ROM_DIS`), `CFG_Q1` (`RAM_DIS`), `CFG_Q4–Q7`, and `~{EXP_CS0–1}`, sacrificing spare UART pins (`~{UART_OUT2}`, `~{UART_DTR}`, `~{UART_OUT1}`).
- [x] Add self-reset capability by connecting `U10` `~{UART_OUT2}` (Pin 31) to `~{RESET}` via protection diode `D6` (`1N5819` Schottky, cathode to `~{UART_OUT2}`, anode to `~{RESET}`).
- [x] Add 3.0 mm red status LED (`D7`) with `1.0 kΩ` current-limiting resistor (`R7`) to `+5V` connected to `U10` `~{UART_OUT1}` (Pin 34).
- [x] Add 3.0 mm red HALT status LED (`D8`) with `1.0 kΩ` current-limiting resistor (`R8`) to `+5V` connected to Z80 CPU `U4` `~{HALT}` (Pin 18).
- [x] Update DESIGN_DECISIONS with revised expansion bus pinout, design rationale, and reverse-install analysis.
- [x] Update inverter on UART_INT to single transistor open-collector instead of 74HCT14 TTL inverter.
- [x] Update SW1 to custom E-Switch 500SSP1S1M2QEA

## PCB layout
- [x] Use built-in KiCAD footprints whenever possible and request clarification for exceptions such as input power switch (`SW1` = `kilby-core-z-v1-0:SW_Slide_Power_SPDT`).
- [x] Require PCB layout footprint pins to align to the 2.54 mm / 1.27 mm metric grid (exact coordinates unlocked until KiCad placement/routing).
- [x] PCB layout outline centered in the drawing at `X=200.0 mm, Y=150.0 mm` clear of the lower-right data box and sheet boundaries.
- [x] Document non-overlapping zone spacing and board-relative edge overhangs (`0–160.0 mm` × `0–100.0 mm`): `J5` hood & external pins extend past `Y=100.0 mm` bottom edge, and `J4`/`J2`/`J3` hoods & external pins extend past `X=160.0 mm` right edge.
- [x] Power input barrel jack (`J1`) placed on lefthand side of PCB towards the top.
- [x] Voltage regulator (`U1` `Package_TO_SOT_THT:TO-220-3_Horizontal_TabDown` + horizontal `HS1` `Heatsink:Heatsink_AAVID_TV5G_TO220_Horizontal`) placed near top-left corner to prevent operators from accidentally touching hot regulator.
- [x] Power switch (`SW1`) placed next to the barrel jack on the lefthand side of PCB.

## Other
- [x] Verify the KiCAD symbols match the downloaded datasheets. *(Verified all BOM symbols against KiCad 9 `/usr/share/kicad/symbols/` and updated `U2`, `U3`, `X1/X2`, `U8`, `U10`, `J3` in `COMPONENTS.md`.)*
- [x] Verify the KiCAD footprints match the downloaded datasheets. *(Verified all BOM footprints against KiCad 9 `/usr/share/kicad/footprints/` + `kilby-core-z-v1-0.pretty/` and updated `J3` and `TP1–TP13` in `COMPONENTS.md`.)*
