# 5V LED Status Indicator

A beginner-level but professionally presented 5 V LED status indicator on a single-layer
through-hole PCB, designed in KiCad 10 and fully verified with ERC and DRC.

![Schematic](docs/schematic.svg)

## Overview

The LED illuminates whenever a 5 V DC supply is connected to J1.

| Ref | Component | Value / Spec | Footprint |
|-----|-----------|--------------|-----------|
| J1  | 2-pin connector | 2.54 mm pitch, THT | `Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical` |
| R1  | Resistor | 1 kΩ, 1 %, 0.25 W | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm_Horizontal` |
| D1  | LED | Red, 5 mm, THT | `LED_THT:LED_D5.0mm` |

## Circuit

```
J1.1 (+5V) ── R1 ── D1 anode (A) ── D1 cathode (K) ── J1.2 (GND)
```

- J1 pin 1 = +5V input, J1 pin 2 = GND
- LED cathode (K, pin 1) goes to GND, anode (A, pin 2) to the resistor

### Design calculations

- Current: I = (5 V − 2 V) / 1 kΩ ≈ **3 mA** (red LED Vf ≈ 2 V)
- R1 dissipation: P = I²R ≈ **9 mW** of 250 mW allowed
- A typical 5 mm red LED is rated 20 mA continuous, so 3 mA is well within limits

## PCB

![PCB](docs/pcb_layout.svg)

3D render:

![3D render](docs/pcb_3d.png)

- 40 × 25 mm board, 1.6 mm thick, **single layer** – all routing on F.Cu, no vias
- 0.4 mm tracks
- All three nets fully routed:
  - `+5V` : J1.1 → R1.1
  - `Net-(D1-A)` : R1.2 → D1 anode
  - `GND` : D1 cathode → J1.2
- J1 pin 1 is the rectangular pad (pin-1 marker)

## Verification

| Check | Result |
|-------|--------|
| ERC (KiCad 10.0.9) | **0 errors, 0 warnings** |
| DRC (KiCad 10.0.9) | **0 errors, 0 unconnected pads** (1 cosmetic "local override" warning on D1) |

Reports: [`reports/erc_report.txt`](reports/erc_report.txt), [`reports/drc_report.txt`](reports/drc_report.txt)

Reproduce with:

```
kicad-cli sch erc --severity-all 5V_LED_Status_Indicator.kicad_sch
kicad-cli pcb drc --severity-all 5V_LED_Status_Indicator.kicad_pcb
```

## Repository layout

```
.
├── 5V_LED_Status_Indicator.kicad_pro    KiCad project
├── 5V_LED_Status_Indicator.kicad_sch    Schematic
├── 5V_LED_Status_Indicator.kicad_pcb    PCB layout
├── BOM.csv                             Bill of materials
├── docs/                               Schematic PDF/SVG, PCB SVG
├── reports/                            ERC and DRC reports
└── manufacturing/                      Gerbers + Excellon drill file
```

## Opening the project

1. Open KiCad 10 (or 9+).
2. **File → Open Project** → `5V_LED_Status_Indicator.kicad_pro`
3. Schematic: **Tools → Electrical Rules Check (ERC)**
4. PCB: **Tools → Design Rules Check (DRC)**
5. Manufacturing output is in `manufacturing/` (Gerbers + drill).

## License

MIT – see [LICENSE](LICENSE).
