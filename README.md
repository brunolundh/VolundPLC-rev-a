# VölundPLC Embla — Rev A (review)

Public snapshot of **schematic and PCB** for review. The main project repo stays private.

**English:** Hardware review pack for Embla, a 24 V DIN-rail ESP32-S3 PLC (6 DI, 4 DO, 2 relays, 1× 0–10 V AI, USB-C, internal RS-485/HBUS). Not a certified product. See folders below.

## What this is

Embla is the main PLC module in VölundPLC: ESP32-S3-WROOM-1-N16R8, Phoenix **BC 107,6** envelope, fused 24 V in, ideal-diode reverse protection, 3V3 buck.

Standalone use does not need HBUS. HBUS is only for joining expansion modules on the rail.

## Board preview

| Front | Back |
|-------|------|
| ![PCB front](images/PCB_Front.png) | ![PCB back](images/PCB_Back.png) |

## Review files

| Path | What |
|------|------|
| [`schematic/SCH_Embla_2026-08-30.pdf`](schematic/SCH_Embla_2026-08-30.pdf) | Schematic |
| [`gerber/Gerber_PCB_REV1_2026-08-30.zip`](gerber/Gerber_PCB_REV1_2026-08-30.zip) | 4-layer Gerber (REV1) |
| [`source/ProPrj_VolundPLC_2026-08-30.epro2`](source/ProPrj_VolundPLC_2026-08-30.epro2) | EasyEDA Pro project |
| [`images/PCB_Front.png`](images/PCB_Front.png) / [`PCB_Back.png`](images/PCB_Back.png) | Layout renders |
| [`bom/Embla-Rev-A-lcsc.csv`](bom/Embla-Rev-A-lcsc.csv) | LCSC / EasyEDA parts list |
| [`drawings/Embla-PCB-outline-BC-107-6.dxf`](drawings/Embla-PCB-outline-BC-107-6.dxf) | Board outline for BC 107,6 |
| [`docs/architecture-rev-a.md`](docs/architecture-rev-a.md) | Architecture / pin map |
| [`docs/power-budget-rev-a.md`](docs/power-budget-rev-a.md) | Power budget |
| [`docs/easyeda-vs-flux-changes.md`](docs/easyeda-vs-flux-changes.md) | EasyEDA vs Flux part changes |

## Snapshot notes

- Files dated **2026-08-30**. TP1–TP12 should be on the board.
- This is a first PCB spin. No CE, not for installed electrical cabinets.

## Please look at

1. 24 V path: inlet → fuse → ideal diode (LM74700 + MOSFET) → buck and loads  
2. Field I/O protection and connector pin order (J4 / J5)  
3. USB-C, ESP32-S3, antenna keepout  
4. Fit vs BC 107,6 outline  
5. Anything that would brick a first assembly

Issues: open a GitHub issue on this repo, or write to Christer.

## Licence

No open-source licence yet. Review and comment freely. Do not manufacture for sale from these files without asking.
