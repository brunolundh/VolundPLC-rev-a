# VölundPLC Embla — Rev A (review)

Public snapshot of **schematic and PCB** for review. The main project repo stays private.

**English:** Hardware review pack for Embla, a 24 V DIN-rail ESP32-S3 PLC (6 DI, 4 DO, 2 relays, 1× 0–10 V AI, USB-C, internal RS-485/HBUS). Not a certified product. See folders below.

## What this is

Embla is the main PLC module in VölundPLC: ESP32-S3-WROOM-1-N16R8, Phoenix **BC 107,6** envelope, fused 24 V in, ideal-diode reverse protection, 3V3 buck.

Standalone use does not need HBUS. HBUS is only for joining expansion modules on the rail.

## Review files

| Path | What |
|------|------|
| [`schematic/SCH_Embla_2026-08-26.pdf`](schematic/SCH_Embla_2026-08-26.pdf) | Schematic (8 sheets) |
| [`schematic/Netlist_VolundPLC_Embla_2026-08-26.tel`](schematic/Netlist_VolundPLC_Embla_2026-08-26.tel) | Netlist from that schematic |
| [`gerber/Gerber_PCB_REV1_2026-08-27.zip`](gerber/Gerber_PCB_REV1_2026-08-27.zip) | JLCPCB-accepted 4-layer Gerber |
| [`bom/Embla-Rev-A-lcsc.csv`](bom/Embla-Rev-A-lcsc.csv) | LCSC / EasyEDA parts list |
| [`drawings/Embla-PCB-outline-BC-107-6.dxf`](drawings/Embla-PCB-outline-BC-107-6.dxf) | Board outline for BC 107,6 |
| [`docs/architecture-rev-a.md`](docs/architecture-rev-a.md) | Architecture / pin map |
| [`docs/power-budget-rev-a.md`](docs/power-budget-rev-a.md) | Power budget |
| [`docs/easyeda-vs-flux-changes.md`](docs/easyeda-vs-flux-changes.md) | EasyEDA vs Flux part changes |

Live CAD is EasyEDA Pro (not in this repo). Flux was the earlier schematic source.

## Snapshot caveats

- Gerber is **2026-08-27**. Test points **TP3, TP6, TP7, TP8** were added on the board after this zip. TP1–TP12 are intended.
- Schematic PDF / netlist are **2026-08-26**. Later net names (e.g. `24V_PROTECTED` vs `NET_1`) may differ in EasyEDA.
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
