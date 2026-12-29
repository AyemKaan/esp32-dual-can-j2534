# ESP32-WROOM-32U Dual-CAN + K-Line + VBATT Direct-OBD Hardware & PETG Enclosure (`Prototype — v2.1.0`)

<div align="center">

![ESP32-WROOM-32U Direct-OBD Hardware & Support-Free PETG Enclosure Preview](enclosure_3d/preview_esp32_ozdisan.png)

### Open-Hardware SAE J1962 Direct-OBD Adapter (`BT Classic SPP` · `BLE` · `Wi-Fi` · `USB`) — 2-Layer Custom PCB Gerbers, BOM/CPL & Support-Free 3D Printable PETG Enclosure
**Lead Systems Engineer:** [Ayem Kaan Yildirim — Automotive Systems & Energy Storage Engineer](https://kaanyildirim.com/)  
**`ATTEND 226A-1202` R/A OBD-II Plug · `38-Pin ESP32-WROOM-32U` (`IPEX`) · Dual-CAN (`TWAI` + `MCP2515`) · `E-L9637D` K-Line · L-Line · `VBATT` · `TPS54302` Buck**

[![Status](https://img.shields.io/badge/Status-Prototype%20(Unbuilt)-yellow.svg)](#)
[![Release](https://img.shields.io/badge/Release-v2.1.0-blue.svg)](https://github.com/AyemKaan/esp32-dual-can-j2534/releases)
[![Hardware](https://img.shields.io/badge/Hardware-ESP32--WROOM--32U%20(38--Pin)-orange.svg)](#2-esp32-wroom-32u-38-pin-header--obd-ii-pinout)
[![Custom PCB](https://img.shields.io/badge/Custom%20PCB-74.00%C3%9750.00%20mm%20Gerbers-10b981.svg)](#3-2-layer-custom-pcb-7400--5000--160-mm)
[![3D Enclosure](https://img.shields.io/badge/3D%20Enclosure-PETG%20Zero--Supports-0ea5e9.svg)](#5-3d-printable-petg-enclosure-enclosure_3d)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

</div>

---

> [!WARNING]
> **PROTOTYPE — NOT YET FABRICATED OR PHYSICALLY TESTED (`v2.1.0`)**
> - **Build Status:** This hardware design is an **unbuilt prototype**. Both the 2-layer PCB and 3D printable PETG enclosure have passed automated **mathematical copper DRC** (`≥ 0.20 mm` clearance, `71/71` nets connected) and **3D boolean collision checks** (`7/7` zero-collision, `3/3` watertight STLs), **but have NOT yet been physically fabricated, assembled, bench-tested, or vehicle-tested.** Companion ESP32 firmware (`Bluetooth Classic SPP` / `BLE` / `Wi-Fi` / `USB`) is not yet published.
> - **Before Ordering or Connecting:** Independently inspect the Gerbers and physical connector/module footprints (`ATTEND 226A-1202` and your exact 38-pin `ESP32-WROOM-32U` board), perform unpowered multimeter continuity/resistance checks, and verify `+12V → ~4.85V` on the bench **before** plugging into a vehicle.
> - **Supported Physical Layers:** **HS-CAN** (`CAN 2.0B`, up to `1 Mbps`, OBD Pins `6/14`, internal `TWAI` + `SN65HVD230DR`), **MS-CAN** (`CAN 2.0B`, default `125 kbps`, OBD Pins `3/11`, `MCP2515T-I/SO` + `SN65HVD230DR`), **K-Line** (`ISO 9141-2 / ISO 14230 KWP2000`, OBD Pin `7`, `E-L9637D013TR` at `3.3V` logic), optional **L-Line** wake-up (OBD Pin `15`, `2N7002,215` open-drain), and protected **`VBATT`** sensing (`100k/22k 1%` + `10 nF` + `BAT54SLT1G` → `IO34 / ADC1_CH6`, safe while Bluetooth/Wi-Fi is active).
> - **External Antenna Required:** The **`ESP32-WROOM-32U`** module (`ESP32-D0WD`, Classic BT `v4.2 BR/EDR` + `BLE` + `Wi-Fi`) has **no onboard PCB antenna** and ships bare. Attach a **`2.4 GHz IPEX / U.FL`** adhesive copper/FPC antenna (e.g., `AH2G.303`) and mount it flat inside the top PETG lid.
> - **Out-of-Scope Physical Layers:** **`CAN-FD`**, **`DoIP / Ethernet`**, GM single-wire **`SW-CAN (Pin 1)`**, and legacy US **`J1850 PWM/VPW`** are **not** supported. For hardware `CAN-FD` and full Windows J2534-1/2 DLL suite, see [`AyemKaan/teensy4-dual-can-j2534`](https://github.com/AyemKaan/teensy4-dual-can-j2534).

---

## 1. Overview & System Architecture

This compact **Direct-OBD** hardware platform mounts the **`ATTEND 226A-1202`** right-angle DIP 16-pin male SAE J1962 connector directly onto the `-X` edge of a **`74.00 × 50.00 mm`** 2-layer carrier PCB, eliminating bulky intermediate cable harnesses. A removable **38-pin (`2×19`) `ESP32-WROOM-32U`** development board (`DevKitC V4`, `Micro-USB + CP2102`) plugs onto `2×19` female headers above the low-profile SMD bay.

```mermaid
flowchart LR
    OBD["SAE J1962 Male Plug<br/>(ATTEND 226A-1202 R/A DIP)"] -->|"Pin 16 (+12V) · Pins 4+5 (GND)"| PWR["500mA PTC · B340A · SMBJ18A<br/>TPS54302 Buck (5.18V) · B340A OR-ing"]
    PWR -->|"~4.85V to 5V (B19)"| MCU["ESP32-WROOM-32U (38-Pin)<br/>BT Classic SPP · BLE · Wi-Fi · Micro-USB"]
    PWR -->|"P12V_BUS → 100k/22k + BAT54S"| ADC["VBATT Sensing<br/>(IO34 / ADC1_CH6)"] --> MCU
    OBD <-->|"Pins 6 / 14 (HS-CAN1)"| CAN1["U2: SN65HVD230DR<br/>(3.3V · 10k Rs)"] <-->|"IO21 / IO22 (TWAI)"| MCU
    OBD <-->|"Pins 3 / 11 (MS-CAN2)"| CAN2["U3: SN65HVD230DR +<br/>U4: MCP2515T-I/SO (8 MHz)"] <-->|"SPI (18/19/23, CS=5, INT=14)"| MCU
    OBD <-->|"Pin 7 (K-Line)"| KL["U5: E-L9637D013TR<br/>(3.3V VCC · 560Ω 1W)"] <-->|"IO16 (RX) / IO17 (TX)"| MCU
    MCU -->|"IO4 (L_TX)"| LL["Q1: 2N7002,215 (Opt.)<br/>(560Ω 1W Pull-Up)"] -->|"Pin 15 (L-Line)"| OBD
```

### Unified System Schematic (`v2.1.0`)

![ESP32-WROOM-32U Direct-OBD Schematic](assets/esp32_obd_schematic.png)

---

## 2. `ESP32-WROOM-32U` (38-Pin) Header & OBD-II Pinout

### `ATTEND 226A-1202` Right-Angle DIP 16-Pin OBD-II Pinout (`J1`, `4.00 × 3.00 mm`, `Ø1.35 mm` Drill)
*Verified directly against official engineering drawing `226A-1202_B_1` (`Front View` + `SECTION A-A` + `RECOMMENDED LAYOUT TOP VIEW`) and the SAE J1962 Type A standard. Mating mouth faces `-X` (`PCB EDGE` at `X = 0`), wide latch side faces `+Z` (top).*

| Row | `Y=39` | `Y=35` | `Y=31` | `Y=27` | `Y=23` | `Y=19` | `Y=15` | `Y=11` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Front (`X=1.35`, narrow)** | Pin `16` (`+12V`) | Pin `15` (`L_LINE`) | Pin `14` (`CAN1_L`) | Pin `13` (`NC`) | Pin `12` (`NC`) | Pin `11` (`CAN2_L`) | Pin `10` (`NC`) | Pin `9` (`NC`) |
| **Rear (`X=4.35`, wide/latch)** | Pin `8` (`NC`) | Pin `7` (`K_LINE`) | Pin `6` (`CAN1_H`) | Pin `5` (`GND`) | Pin `4` (`GND`) | Pin `3` (`CAN2_H`) | Pin `2` (`NC`) | Pin `1` (`NC`) |

### 38-Pin `ESP32-WROOM-32U` (`DevKitC V4`) Header Mapping (`MOD1`, `2×19`, `25.40 mm` Pitch, `IPEX -X`, `Micro-USB +X`)

| Signal / Bus | ESP32-32U Silkscreen | Header Pad | Carrier Interface |
| :--- | :--- | :---: | :--- |
| **5V Input (from Vehicle)** | `5V` | `B19` | `1812L050/60MR` → `B340A-13-F` → `SMBJ18A-HT` → `TPS54302DDCR` (`NR5020-150M` 15µH, `100k/13k` = `5.18V`) → `B340A-13-F` (`~4.85V` at `5V`) |
| **3.3V Logic Supply** | `3V3` | `B1` | Powers `U2`, `U3`, `U4 (MCP2515T-I/SO)`, `U5 (E-L9637D013TR VCC)`, `D2` |
| **Common Ground** | `GND` | `T1`, `T7`, `B14`, `B18` | Tied to solid `B.Cu` GND plane & OBD Pins `4 + 5` (bridged) |
| **HS-CAN1 (`500 kbps`)** | `21` / `22` | `T6` / `T3` | `U2 (SN65HVD230DR)` + `10k` (`RC0805JR-0710KL`) → OBD Pins `6 / 14` |
| **MS-CAN2 (`125 kbps`)** | `18/19/23`, `5`, `14` | `T9/T8/T2`, `T10`, `B12` | `U4 (MCP2515T-I/SO)` + `Y1 (RH100-8.000-16-3030-TR-N)` + `U3 (SN65HVD230DR)` → OBD Pins `3 / 11` |
| **K-Line (`ISO9141 / KWP`)** | `16` / `17` | `T12` / `T11` | `U5 (E-L9637D013TR)` + `R3 (560Ω 1W)` + `C4 (2.2nF)` → OBD Pin `7` |
| **L-Line Wake-Up (Opt.)** | `4` | `T13` | `Q1 (2N7002,215)` + `R5 (100Ω)` + `R6 (22k)` + `R4 (560Ω 1W)` → OBD Pin `15` |
| **Battery Voltage (`VBATT`)** | `34` (`ADC1_CH6`) | `B5` | `100k / 22k 1%` + `10nF` + `BAT54SLT1G` (safe while Bluetooth/Wi-Fi is active) |

---

## 3. 2-Layer Custom PCB (`74.00 × 50.00 × 1.60 mm`)

![ESP32-WROOM-32U Direct-OBD Carrier PCB Layout](assets/esp32_pcb_layout.png)

- **Ready-to-Manufacture Gerbers:** [`hardware_pcb/ESP32_WROOM32U_OBD_Ozdisan_Gerbers_v2.1.0.zip`](hardware_pcb/ESP32_WROOM32U_OBD_Ozdisan_Gerbers_v2.1.0.zip) (upload directly to JLCPCB / PCBWay)
- **BOM & Pick-and-Place:** [`hardware_pcb/BOM_ESP32_Ozdisan_PCB.csv`](hardware_pcb/BOM_ESP32_Ozdisan_PCB.csv) · [`hardware_pcb/CPL_ESP32_Ozdisan_PCB.csv`](hardware_pcb/CPL_ESP32_Ozdisan_PCB.csv)
- **Automated DRC Verification:** **`≥ 0.20 mm`** copper-to-copper clearance across all net pairs on `F.Cu` & `B.Cu`, **100% electrical connectivity across all 71 nets (`166` pads, `69` vias, `231` traces)**, and an unbroken **`3151.5 mm²` solid `B.Cu` ground plane** (no PCB RF keepout needed since `WROOM-32U` uses an external IPEX antenna).
- **Female Headers Needed:** Order **2× `DS1023-1X40S21`** (`1×40`, `2.54 mm` pitch female header) and cut one `1×19` strip from each to form the `2×19` socket.

---

## 4. Complete Bill of Materials (`35` SMD + `2` THT = `37` Parts)

*All SMD passives, ICs, connectors, and headers matched to verified in-stock part numbers (`BOM_ESP32_Ozdisan_PCB.csv`):*

| Designator(s) | Qty | Comment / Value | Footprint | Özdisan Part # | Mount | Notes |
| :--- | :---: | :--- | :--- | :--- | :---: | :--- |
| **`J1`** | 1 | `ATTEND 226A-1202 OBD-II R/A` | `OBD2_ATTEND_226A-1202_RA_4x3mm` | `226A-1202` | THT | Right-angle DIP male OBD-II on `-X` edge (`4×3 mm`, `Ø1.35 mm` drill) |
| **`MOD1`** | 1 | `ESP32-WROOM-32U 38-Pin` | `ESP32_DevKitC_V4_38P_25.4mm` | `2× DS1023-1X40S21` + Robotistan `#24197` | THT | `Micro-USB + CP2102`, `IPEX -X`, `USB +X`; add external `2.4 GHz IPEX` antenna |
| **`F1`** | 1 | `500mA 60V PTC` | `1812_PTC` | `1812L050/60MR` | SMD | Littelfuse resettable automotive input fuse |
| **`D3`, `D5`** | 2 | `B340A 40V 3A` | `SMA_DO-214AC` | `B340A-13-F` | SMD | `D3`: reverse polarity · `D5`: `5V` OR-ing diode → `5V (B19)` |
| **`D1`** | 1 | `SMBJ18A 600W` | `SMB_DO-214AA` | `SMBJ18A-HT` | SMD | Hottech `600W` automotive load-dump TVS |
| **`C7`** | 1 | `10uF 50V` | `1206` | `CL31A106KBHNNNE` | SMD | Samsung buck input capacitor |
| **`U7`** | 1 | `TPS54302DDCR` | `SOT-23-6` | `TPS54302DDCR` | SMD | TI `4.5–28V 3A` synchronous buck → `5.18V` |
| **`C16`** | 1 | `100nF 50V` | `0805` | `CL21B104KBCNNNC` | SMD | Buck bootstrap capacitor |
| **`L1`** | 1 | `15uH 1.25A` | `IND_SMD_5x5mm_NR5020` | `NR5020-150M` | SMD | Core Master `5×5×2 mm` shielded power inductor |
| **`C8`** | 1 | `22uF 10V` | `0805` | `CL21A226MPCLRNC` | SMD | Samsung buck output capacitor |
| **`R11`, `R1`** | 2 | `100k 1%` | `0805` | `0805S8F1003TDE` | SMD | `R11`: buck FB upper · `R1`: `VBATT` divider top |
| **`R12`** | 1 | `13k 1%` | `0805` | `RC0805FR-0713K` | SMD | Yageo buck FB lower (`5.18V` out) |
| **`U2`, `U3`** | 2 | `SN65HVD230DR` | `SOIC-8_3.9x4.9mm_P1.27mm` | `SN65HVD230DR` | SMD | TI `3.3V` CAN transceivers (`U2`: HS-CAN1, `U3`: MS-CAN2) |
| **`R7`, `R8`** | 2 | `10k 5%` | `0805` | `RC0805JR-0710KL` | SMD | Yageo `U2` / `U3` slope-control `Rs` resistors |
| **`U4`** | 1 | `MCP2515T-I/SO` | `SOIC-18W_7.5x11.5mm_P1.27mm` | `MCP2515T-I/SO` | SMD | Microchip SPI CAN2 controller (`MS-CAN 125 kbps`) |
| **`Y1`** | 1 | `8MHz 16pF` | `Crystal_SMD_3225-4Pin` | `RH100-8.000-16-3030-TR-N` | SMD | Raltron `3225` 4-pin clock crystal |
| **`C11`, `C12`** | 2 | `22pF 50V` | `0805` | `CL21C220JBANNNC` | SMD | Samsung `C0G/NP0` `Y1` load capacitors |
| **`C2`, `C5`, `C6`, `C18`** | 4 | `100nF 50V` | `0805` | `CL21B104KBCNNNC` | SMD | `3.3V` logic decoupling (`U5`, `U2`, `U3`, `U4`) |
| **`U5`** | 1 | `E-L9637D013TR` | `SOIC-8_3.9x4.9mm_P1.27mm` | `E-L9637D013TR` | SMD | STM ISO9141 / KWP2000 K-Line transceiver (`VCC = 3.3V` ONLY) |
| **`C3`** | 1 | `100nF 100V` | `0805` | `AC0805KKX7R0BB104` | SMD | Yageo AEC-Q200 `U5` `VS (+12V)` decoupling |
| **`C4`** | 1 | `2.2nF 50V` | `0805` | `CL21B222KBANNNC` | SMD | Samsung K-Line EMI suppression capacitor |
| **`R3`, `R4`** | 2 | `560R 1W 1%` | `2512_1W` | `25121WF5600T4E` | SMD | RoyalOhm K-Line & L-Line `+12V` pull-up resistors |
| **`Q1`** | 1 | `2N7002,215` | `SOT-23` | `2N7002,215` | SMD | Nexperia optional L-Line open-drain N-MOSFET |
| **`R5`** | 1 | `100R 1%` | `0805` | `ERJ6ENF1000V` | SMD | Panasonic AEC-Q200 `Q1` gate series resistor |
| **`R2`, `R6`** | 2 | `22k 1%` | `0805` | `RC0805FR-0722KL` | SMD | `R2`: `VBATT` bottom · `R6`: `Q1` gate pull-down |
| **`C1`** | 1 | `10nF 100V` | `0805` | `CL21B103KCANNNC` | SMD | Samsung `VBATT` ADC noise filter |
| **`D2`** | 1 | `BAT54SLT1G` | `SOT-23` | `BAT54SLT1G` | SMD | ON Semi dual Schottky clamp protecting `IO34` |

---

## 5. 3D-Printable PETG Enclosure (`enclosure_3d/`)

- **Outer Dimensions:** **`79.90 × 64.40 × 26.64 mm`** (`~39.0 g` sliced PETG, sleek low `26.6 mm` height)
- **Verification:** **`7/7 [PASS]`** zero-collision boolean tests (`vol = 0.0000 mm³`) across `ATTEND 226A-1202` flange/latch, carrier PCB, `2×19` headers, 38-pin `ESP32-WROOM-32U`, and `+X` Micro-USB cable plug; **`3/3` watertight STLs** (`z_min = 0.0000`).
- **Support-Free Drop-In Assembly:** Solid flat bottom floor (`1.68 mm`); left `-X` wall uses a top-open U-slot (`42.6 mm` wide) so the assembled PCB + `ATTEND 226A-1202` drops straight in, closed cleanly by a downward bridge tab on the top lid (`0.70 mm` above connector latch).
- **Files:**
  - Ready build plate (`250×250 mm`, Anycubic Kobra S1 Combo `0.6 mm` PETG): [`enclosure_3d/complete_build_plate_esp32_ozdisan.3mf`](enclosure_3d/complete_build_plate_esp32_ozdisan.3mf)
  - Individual STLs: [`01_bottom_shell.stl`](enclosure_3d/01_bottom_shell.stl) · [`02_top_shell.stl`](enclosure_3d/02_top_shell.stl) · [`03_tolerance_test_coupon.stl`](enclosure_3d/03_tolerance_test_coupon.stl)
- **Recommended Print Settings:** Dry `PETG`, `245 °C` nozzle / `78–82 °C` Textured PEI, `0.24 mm` layer height, `4` walls, `5` top/bottom shells, `30%` Gyroid infill, **Supports: OFF**. Fasteners: `4 × M3` screws.

---

## Repository Structure

```text
├── assets/
│   ├── esp32_obd_schematic.png                        # Unified schematic (v2.1.0)
│   └── esp32_pcb_layout.png                           # 2-layer PCB layout, GND plane & specs
├── enclosure_3d/
│   ├── 01_bottom_shell.stl                            # Support-free bottom shell (79.9x64.4x24.5 mm)
│   ├── 02_top_shell.stl                               # Top lid with bridge tab, EN/Boot & vents
│   ├── 03_tolerance_test_coupon.stl                   # M3 & standoff fit test coupon
│   ├── complete_build_plate_esp32_ozdisan.3mf         # Ready 2-part plate (~39.0 g PETG)
│   └── preview_esp32_ozdisan.png                      # Exploded, cross-section & print plate preview
├── hardware_pcb/
│   ├── gerbers/                                       # Individual RS-274X, drill & job files
│   ├── BOM_ESP32_Ozdisan_PCB.csv                      # Complete 35-SMD + 2-THT BOM
│   ├── CPL_ESP32_Ozdisan_PCB.csv                      # Top-side Pick & Place coordinates (35 SMD)
│   └── ESP32_WROOM32U_OBD_Ozdisan_Gerbers_v2.1.0.zip  # Ready-to-upload JLCPCB/PCBWay archive
├── LICENSE                                            # GNU General Public License v3.0 (GPL-3.0)
└── README.md                                          # Project documentation
```

---

## Engineering & Lead Developer

Engineered by **[Ayem Kaan Yildirim](https://kaanyildirim.com/)** — *Automotive Systems & Energy Storage Engineer*.  
Companion Windows SAE J2534-1/2 PassThru Suite (Teensy 4.0): [`AyemKaan/teensy4-dual-can-j2534`](https://github.com/AyemKaan/teensy4-dual-can-j2534).  
See [LICENSE](LICENSE) (GNU GPL-3.0) for terms of use. Not affiliated with Espressif, ATTEND, Texas Instruments, Microchip, STMicroelectronics, SAE International, Ford, Mazda, Toyota, Volkswagen AG, BMW, Mercedes-Benz, or Volvo Car Corporation.

---

## License & Mandatory Attribution (GNU GPL-3.0 Section 7(b))

- **Author:** [Kaan Yıldırım (Ayem Kaan Yildirim)](https://kaanyildirim.com/) · [GitHub](https://github.com/AyemKaan) · [Repository](https://github.com/AyemKaan/esp32-dual-can-j2534)
- **License:** Copyright (C) 2026 [Kaan Yıldırım](https://kaanyildirim.com/) — Licensed under the **GNU General Public License v3.0 (GPL-3.0)** (`SPDX-License-Identifier: GPL-3.0-or-later`). See [LICENSE](LICENSE).
- **Mandatory Attribution Notice (GNU GPL-3.0 Section 7(b)):** Any copy, fork, redistribution, or derivative work must visibly retain **`Kaan Yıldırım`**, **`https://kaanyildirim.com/`**, and **`https://github.com/AyemKaan/esp32-dual-can-j2534`** in source headers, documentation, exported reports, console banners, and interactive user interfaces (*Appropriate Legal Notices*). Removing attribution or closing the source terminates license rights. See [NOTICE](NOTICE).
