# Kilby Video & Peripheral Controller (`RP2350` Hybrid CRTC/GDP) — Architecture Notes
**Date:** December 25, 2026  
**Target Host System:** Kilby Z80 Single-Board Computer (`kilby-core-z-v1-0` via 50-pin expansion bus)  
**Target Controller:** Raspberry Pi Pico 2 (`RP2350`, 150 MHz dual Cortex-M33, 520 KB internal SRAM, 3× PIO blocks / 12 state machines)  
**Project Status:** Concept & architectural planning (staged for future development after completing Floptini and core Kilby hardware)

---

## 1. Core Concept
Design a single-chip **hybrid Graphics Display Processor (GDP) / Video Display Processor (VDP)** expansion card for the Kilby Z80 SBC using a Raspberry Pi Pico 2 (`RP2350`). The architecture merges the strengths of two classic vintage display controllers into a unified raw-bitmap engine backed purely by internal SRAM:

* **From the NEC uPD7220 (GDC):** Command/parameter FIFO register model (`STATUS`, `COMMAND`, `PARAM`) with hardware-accelerated vector primitives (lines, circles, arcs, rectangles) ideal for CAD, plotting, and structured graphics.
* **From the Yamaha V9938/V9958 (VDP):** High-speed rectangular **BitBLT** operations (`HMMC`, `HMMM`, `YMMM`), logical raster operations (`XOR`, `OR`, `AND`, transparency color-keying), and off-screen VRAM storage for sprite sheets, fonts, and double-buffering—eliminating the Z80's slow pixel-pushing bottleneck.
* **Bonus Integrated Peripherals:** Native **PS/2 Keyboard and Mouse** interfaces handled by spare PIO state machines and exposed over the same Z80 I/O port block (with optional hardware mouse cursor overlay).

---

## 2. Memory & Video Mode Trade-Offs (520 KB Internal SRAM)

| Resolution & Color Depth | Framebuffer Size | Free SRAM Remaining | Dot Clock & System Clock | Feasibility & Intended Use |
| :--- | :--- | :--- | :--- | :--- |
| **640×480 @ 8-bit** (256 colors) | **307,200 B** (~300 KB) | **~212 KB** | `25.0 MHz` dot clock (`150 MHz ÷ 6`) | **Primary Hi-Res Mode.** Ideal for 80-column text, CAD/vector drawing, and GUI desktops with ~212 KB off-screen VRAM for fonts, icons, and BitBLT scratch space. |
| **320×240 @ 8-bit** (256 colors, 2× scaled) | **76,800 B** (~75 KB) | **~445 KB** | `25.0 MHz` VGA timing (2× pixel/line repeat) | **Fast Retro / Action Mode.** Cuts Z80 bus bandwidth by 4× and allows tear-free double-buffering (page flipping) plus large off-screen tile/sprite sheets. |
| **800×600 @ 8-bit** (256 colors) | **480,000 B** (~469 KB) | **~51 KB** | `40.0 MHz` dot clock (`160 MHz ÷ 4`) | **Not Recommended.** Leaves almost zero headroom for command queues, off-screen sprite/font caches, or BitBLT buffers. *(Viable only if reduced to 4-bit / 16 colors at ~234 KB.)* |

---

## 3. Complete 26-Pin Native GPIO Budget (Zero Expanders Needed)
The standard Raspberry Pi Pico 2 exposes **26 user GPIOs** (`GP0–GP22` and `GP26–GP28`), accommodating VGA output, the Z80 bus interface, and both PS/2 ports natively without external serial-to-parallel shift registers:

| Subsystem | Signals | Pin Count | Notes |
| :--- | :--- | :---: | :--- |
| **VGA Video Output** | `R[2:0]`, `G[2:0]`, `B[2:0]` (R3G3B2 DAC) + `HSYNC`, `VSYNC` | **10** | Unidirectional outputs; assign `GP26–GP28` (strictly 3.3V-only pins) here. |
| **Z80 Expansion Bus** | `D0–D7` (8), `A0` / Register Select (1), `/CS` (1), `/RD` (1), `/WR` (1) | **12** | PIO-latched I/O port interface (`74HCT138`/`688` address decode on card). |
| **PS/2 Peripherals** | `KBD_CLK`, `KBD_DATA`, `MSE_CLK`, `MSE_DATA` | **4** | Open-collector serial inputs sampled by a dedicated PIO state machine. |
| **Total** | | **26** | **100% native fit on Pico 2** |

---

## 4. Hardware & Electrical Design Reminders
* **5V Bus & PS/2 Level Translation:** Use bidirectional transceivers (`74LVC245` / `74HCT245`) gated by `/CS` and `/RD` on the Z80 bus (and level-shifting / open-collector buffers on the PS/2 lines) to prevent back-powering the RP2350 if the Kilby host powers up before the Pico's 3.3V rail.
* **Pin Assignment Safety:** Keep all 5V-interfacing signals on `GP0–GP22` (5V-tolerant only when 3.3V VDD is active) and reserve `GP26–GP28` exclusively for the unidirectional VGA resistor-ladder DAC.
* **RP2350 Pull-Down Erratum (E9):** Disable internal GPIO pull-downs in firmware and use clean external pull-up resistors (e.g., `10 kΩ`) on `/CS`, `/RD`, `/WR`, and PS/2 lines.

---

## 5. Planned RP2350 Internal Architecture
* **PIO Block 0 (Video Engine):** Generates VGA `HSYNC`/`VSYNC` timing and streams 8-bit pixels via DMA ring buffers from SRAM at the exact pixel clock with zero CPU overhead.
* **PIO Block 1 (Z80 Bus Interface):** Decodes `/CS` + `/RD`/`/WR` in nanoseconds, pushing incoming Z80 command/data writes into a hardware RX FIFO (zero `WAIT` states required for Z80 writes) and serving status/VRAM/PS/2 reads.
* **PIO Block 2 (PS/2 Receiver):** Captures ~10–16 kHz PS/2 keyboard scan codes and mouse movement packets into RX FIFOs.
* **Core 0 / Core 1 Split:** Dedicate one Cortex-M33 core to bus/FIFO servicing and PS/2 state management, and the second core as a dedicated **2D Graphics Co-Processor** executing uPD7220 vector primitives and V9938-style BitBLT commands inside internal SRAM.
