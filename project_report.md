# ESP32-S3 USB-C IEM DAC / Amp — Project Report

> [!NOTE]
> **Project:** `ESP32_S3_USBC_IEM_DAC` | **Board Size:** `64.0 × 38.0 mm` (4-Layer `JLC04161H-7628`, `ENIG`) | **Status:** Routed, `0` DRC Errors, Saved in EasyEDA Pro & Committed for GitHub

---

## 1. Signal & Power Architecture

```mermaid
flowchart LR
  USBC["USB Type-C (5V + D-/D+)"] -->|"IO19 / IO20 (Native USB)"| MCU["ESP32-S3-WROOM-1"]
  USBC -->|"5V VBUS"| CHG["TP4056 + AO3401A + B5819W"]
  CHG <-->|"VBAT (3.7V)"| BAT["LiPo Battery (JST-PH)"]
  CHG -->|"VSYS_SW"| LDO1["AP2112K-3.3 (+3V3_DIG)"]
  CHG -->|"VSYS_SW -> FB1"| LDO2["LP5907MFX-3.3 (+3V3_ANA)"]
  MCU -->|"I2S (IO4/5/6)"| DAC["PCM5102APWR (32-bit DAC)"]
  DAC -->|"RC Filter + 3:1 Divider"| AMP["TPA6130A2RTJR (0x60)"]
  MCU -->|"I2C (IO8/9) + SD (IO7)"| AMP
  MCU -->|"I2C (IO8/9)"| OLED["0.91 in SSD1306 OLED (0x3C)"]
  ENC["EC11 Rotary + Switch"] -->|"IO15/16/17"| MCU
  AMP -->|"DirectPath L/R"| JACK["3.5 mm TRS (PJ-320A)"]
```

- **Why `ESP32-S3` instead of Classic ESP32:** Classic ESP32 lacks native USB-OTG and cannot receive USB Audio Class (UAC) over Type-C. `ESP32-S3` streams USB audio directly on `IO19/IO20` with no external USB-UART bridge.
- **IEM-Safe Analog Stage:** `PCM5102A` (`2.1 Vrms` line-out) is filtered (`470 Ω / 2.2 nF C0G`) and attenuated `3:1` (`10 kΩ / 4.7 kΩ`) into `TPA6130A2` (`DirectPath`, low output impedance, I2C hardware volume, `IO7` pop-free shutdown), eliminating the need for a noisy 5 V boost converter.
- **Power Isolation:** Digital (`+3V3_DIG`) and ultra-low-noise analog (`+3V3_ANA`) rails are separated with a single `0 Ω` star-ground tie (`R21`).

---

## 2. EasyEDA Pro Verification (`ESP32_S3_USBC_IEM_DAC`)

| Check | Result | Details |
| :--- | :--- | :--- |
| **Schematic (`P1.Schematic1`)** | **Pass** | **59 components**, **48 nets**, SCH DRC: `0` Fatal / `0` Errors |
| **PCB (`PCB1`)** | **Pass** | `64 × 38 mm`, 4-Layer (`Top`, `Inner1` `DGND`/`AGND`, `Inner2` `+3V3_DIG`/`+3V3_ANA`, `Bottom`) |
| **Routing & Ratlines** | **100%** | `678` tracks, `73` vias, **`Ratlines: 0`** |
| **PCB DRC** | **Pass** | **`0` Errors, `0` Warnings** (`DRC Check Complete - No issues found`) |
| **Silkscreen & RF** | **Verified** | `TitanoTheLegend` locked on `Top Silkscreen`; Multi-layer keep-out under `U1` antenna |

![Routed 4-Layer PCB](C:/Users/TiTAN/.gemini/antigravity/brain/2d2ffe18-e654-4020-b80b-37491105a6f4/browser_evidence/62454bd3-09d3-4f7f-86c5-1aaff8cadf04/final_step_1264.png)

> [!IMPORTANT]
> **Before Ordering from JLCPCB:**
> 1. Verify **`CN1` (`PJ-320A`, `C2884926`)** pins `2/3/4/5` against the XKB datasheet (or with a multimeter), as EasyEDA's symbol (`5` = Sleeve) differs from some generic `PJ-320A` drawings (`2` = Sleeve).
> 2. **`U1` (`C2913202`, `N16R8`)** showed `0` LCSC/JLCPCB stock — select **`C2913205` (`N16R2`)** (identical footprint) if ordering SMT assembly.

---

## 3. Sourcing & Cost Summary (`1 USD ≈ 125 BDT`)

| Path | Estimated Cost (BDT) | Notes |
| :--- | :--- | :--- |
| **JLCPCB 4-Layer PCB + SMT (2 pcs assembled, 5 bare PCBs)** | **~৳10,500 – ৳22,300** | Includes PCB (`$15–30`), SMT (`$20–40`), SMD BOM (`$18–20`), courier (`$15–35`), BD customs (`15–35%+`) |
| **Local BD Carts (Available SMD Parts)** | **৳199** (BDTronics) / **৳35** (RoboticsBD) | `AO3401 ×10`, `SS14`, `USB-C SMD` (both shops require `৳250` min order) |
| **Already Owned (Off-Board / Core)** | **৳0** | `ESP32-S3`, `EC11`, `Knob`, `0.91" OLED`, `3.7V LiPo`, `TP4056` module |

---

## 4. Deliverables & Links

- **Component BOM PDF (53 SMD + 9 Off-Board/TH):** [smd_bom_list.pdf](file:///C:/Users/TiTAN/.gemini/antigravity/brain/2d2ffe18-e654-4020-b80b-37491105a6f4/smd_bom_list.pdf)
- **Interactive Schematic:** [usb_c_iem_dac_schematic.html](file:///C:/Users/TiTAN/.gemini/antigravity/brain/2d2ffe18-e654-4020-b80b-37491105a6f4/usb_c_iem_dac_schematic.html)
- **Interactive 4-Layer PCB Viewer:** [usb_c_iem_dac_pcb.html](file:///C:/Users/TiTAN/.gemini/antigravity/brain/2d2ffe18-e654-4020-b80b-37491105a6f4/usb_c_iem_dac_pcb.html)
- **Interactive 3D Enclosure & PCB Viewer:** [usb_c_iem_dac_3d.html](file:///C:/Users/TiTAN/.gemini/antigravity/brain/2d2ffe18-e654-4020-b80b-37491105a6f4/usb_c_iem_dac_3d.html)
- **GitHub Repository:** [githubking32i/ESP32-S3-USBC-IEM-DAC](https://github.com/githubking32i/ESP32-S3-USBC-IEM-DAC) *(run `git push` in `scratch\gh_repo` to sync the updated README + screenshots)*
