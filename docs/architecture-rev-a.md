# Embla Rev A Architecture

**Source:** Flux (2026-08-16)  
**Status:** Current schematic architecture note (not a released PCB)

## Purpose

Embla is the ESP32-S3 central controller for the open-source VölundPLC modular PLC system. Rev A now includes integrated field I/O in addition to native USB-C, watchdog, local 24 V-to-3V3 conversion and internal RS-485/HBUS.

## RS-485 architecture boundary

- Embla contains **only the internal, non-isolated RS-485/HBUS expansion bus** used between mechanically joined VölundPLC modules.
- This internal bus shares system 0 V and protected 24 V through HBUS; galvanic isolation is not required for the mechanically joined module row.
- Communication with external field equipment over RS-485 is **not located on Embla**. It is provided by a separate external-communications expansion module with its own PCB, connector protection and any isolation required by that application.
- The internal Embla transceiver, fixed 120 ohm termination and RS485 TX indicator must not be described as the external field RS-485 port.

See [ADR 0001](../../../docs/decisions/0001-separate-internal-and-external-rs485.md).

## Locked external terminals

**Terminal Block 1 (J4 placeholder, pins 1-9):** `0V, DI1, DI2, DI3, DI4, DI5, DI6, +24V field (24V_PROTECTED tap), 0V`. Board power input is **J2 only** (`24V_IN`); J4 pin 8 is not a second input. See [`easyeda-vs-flux-changes.md`](easyeda-vs-flux-changes.md).

**Terminal Block 2 (J5 placeholder, pins 1-9 representing external positions 10-18):** `AI1, DO1, DO2, DO3, DO4, R1-C, R1-NO, R2-C, R2-NO`

The exact Phoenix BC pluggable terminal series and footprint remain a mechanical open item. Generic 1x9 connector symbols preserve the locked logical order.

## Integrated digital inputs

- Shared 24 V reverse-polarity protection now uses TI LM74700QDBVTQ1 (LCSC C2653623) driving NCEP0178AK (LCSC C216784), a 100 V N-channel TO-252 MOSFET. The old P-channel Q1, 12 V gate zener and gate pull-down were removed. The corrected path is fused `24V_RAW` -> ideal diode -> `24V_PROTECTED`, retaining SMBJ33A D2 on the protected side.
- Six LTV-814S-TA1-A AC-input optocouplers, LCSC **C108051**.
- Each field channel uses 3.6 kΩ total series resistance as two 1.8 kΩ 1206 resistors, a 100 nF / 50 V filter capacitor and an SMBJ33A 600 W TVS to 0 V.
- DI1 and DI2 share one physical three-pin jumper J6: pins 1-2 = PNP/common to 0 V; pins 2-3 = NPN/common to protected +24 V.
- DI3-DI6 are fixed NPN/sinking-field inputs: protected +24 V sources the optocoupler path and the field device sinks the DI terminal.
- Logic outputs are active-low, pulled up to 3V3 through 10 kΩ. There is no direct 24 V path to an ESP32 pin.

## Integrated digital outputs

- U6: Infineon **BTS724G**, LCSC **C82656**, four protected high-side channels (EasyEDA). Flux still has ST VNI4140K-32 / C222177.
- Design use remains 500 mA continuous/channel, 2 A total. BTS724G current capability is well above that.
- Internal current limiting, short-circuit protection, per-channel thermal shutdown and inductive-load demagnetization are used.
- Four 100 kΩ input pull-downs ensure default-off during ESP32 reset/boot.
- ST1/2 and ST3/4 are wired-OR to one active-low `DO_FAULT_N` GPIO with a 10 kΩ pull-up. Open-load in the off state can also pull this net low.

## Relay outputs

- K1/K2: Omron **G2R-1-DC24**, LCSC **C57051**, 24 V / 21.8 mA coils, 10 A resistive contact rating; design export is 6 A potential-free C/NO only.
- Q2/Q3: **2N7002K-SOT23**, LCSC **C332104**, 60 V low-side coil drivers.
- D10/D4: LGE **SS16**, LCSC **C432148**, 60 V / 1 A SMA flyback (EasyEDA). Flux still has PANJIT SS16W_R1_00001 / C268710.
- 100 kΩ MOSFET gate pull-downs ensure default-off. NC contacts are intentionally no-connect.

## Analog input

- AI1 is a protected 0-10 V input to ESP32 ADC1 GPIO1.
- Divider: 15.0 kΩ / 4.99 kΩ, 0.1%, giving **2.496 V nominal at 10.000 V**.
- D13: BZT52C3V0S-7-F, LCSC **C248308**, 3.0 V primary shunt clamp.
- D12: BAT54S-TP, LCSC **C194858**, backup GND/3V3 rail clamps.
- R49 = 1 kΩ and C23 = 100 nF provide an approximately **336 Hz** anti-alias pole including divider Thevenin resistance.
- At a 30 V steady miswire, the revised divider supplies approximately 1.2 mA to the 3.0 V zener while keeping the ADC path protected.

## GPIO allocation

| Function | ESP32-S3 pin | Notes |
|---|---|---|
| AI1 | GPIO1 / ADC1_CH0 | ADC1 avoids ADC2/Wi-Fi conflict |
| Watchdog WDI / SET1 / SET2 | GPIO4, 5, 6 | Existing assignments preserved |
| RS-485 DE/~RE | GPIO7 | Active high transmit enable; 100 kΩ hardware pull-down |
| DO1-DO4 | GPIO8, 9, 10, 11 | VNI inputs, default-low hardware |
| Relay 1/2 | GPIO12, 13 | MOSFET drivers, default-low hardware |
| DI1-DI3 | GPIO14, 15, 16 | Active-low optocoupler outputs |
| RS-485 TX / RX | GPIO17, 18 | Hardware UART through GPIO matrix |
| Native USB D- / D+ | GPIO19, 20 | Existing controlled-impedance pair |
| USB VBUS sense | GPIO21 | Existing divided sense input |
| DI4-DI6 | GPIO38, 39, 40 | Active-low optocoupler outputs |
| DO fault | GPIO41 | Wired-OR active-low status |
| HBUS GPIO X / Y | GPIO2 / GPIO42 | Internal module-bus signals through R57/R75 47Ω; not field wiring; no level shifting |
| Service UART TX / RX | GPIO43 / GPIO44 | Module TXD0/RXD0; nets explicitly MCU-out / MCU-in |
| I2C SDA / SCL | GPIO47 / GPIO48 | One 4.7 kΩ pull-up pair to 3V3 |

Existing assignments were preserved. Strapping GPIO0/3/45/46 were not newly used. GPIO35/36/37 were avoided because they are internally connected to Octal PSRAM on the N16R8 module.

## Channel and status indication

- U14/U15 are Diodes Inc. **74HC14S14-13**, LCSC **C130461**, hex Schmitt-trigger inverters with 100 nF local decoupling each. Their CMOS inputs add negligible load to the existing logic nets.
- LED4-LED9 are ROHM **SML-D13FWT86C**, LCSC **C459722**, green DI1-DI6 indicators. Each uses 1.2 kΩ and is driven from an inverted active-low conditioned DI net, giving about 0.9 mA when the optocoupler state is asserted.
- LED10-LED15 are ROHM **SML-D12Y1WT86**, LCSC **C253534**, yellow indicators. LED10-LED13 show DO1-DO4 command/enable state; LED14/LED15 show relay coil command. Each uses 1 kΩ and a low-side U15 output for about 1.0 mA. Existing command pull-downs make outputs, relays, and these indicators off during reset.
- No verified compact smart RGB LED in the available library was found with both 3.3 V supply operation and guaranteed 3.3 V logic thresholds. The safe fallback is U16 **PCA9633TK,118**, LCSC **C2678673**, driving LED16 over the existing I2C bus at address 0x62. U16 powers from 3V3, defaults all outputs off after POR, and has 100 nF local decoupling. R74/R73 are 47Ω local I2C branch resistors; R51/R52 remain the sole pull-ups.
- LED16 in EasyEDA is XINGLIGHT **XL-1615RGBC-RF**, LCSC **C965840**, top-view 1615 common-anode RGB (Flux still has Kingbright APFA3010LSEKJ3ZGKQBC / C5278712; see [`easyeda-vs-flux-changes.md`](easyeda-vs-flux-changes.md)). R71 = 1.5 kΩ red and R72/R70 = 560Ω green/blue. Pin 2 is common anode to 3V3; pins 1/3/4 are R/G/B cathodes.

## Service, test, and retained indicators

- J7 and J8 are 1x4, 2.54 mm vertical service headers using BOOMELE 2.54-1*4P, LCSC **C91552**. J7 order is 3V3, GND, SDA, SCL; J8 is 3V3, GND, MCU TX, MCU RX. Header 3V3 is output/reference only.
- R51/R52 are the sole I2C pull-up pair, 4.7 kΩ, 0603, populated by default.
- LED1 remains the always-on 3V3 indicator and LED2 remains the buffered RS485 transmit indicator. In EasyEDA both are XINGLIGHT **XL-1608UBC-04**, LCSC **C965807**, with **220 Ω** (R53 / R54). Flux still has ROHM SML-D13FWT86C / C459722 and 820 Ω. LED2 is driven through Q4 from `RS485_DE`, whose pull-down keeps it off during reset/receive.
- The obsolete LED3/Q5/R55/R56 GPIO42 status circuit was removed.
- Reused test points: TP7 24V_PROTECTED, TP1 3V3, TP2 GND, TP3 ESP_EN. Added TP9 RS485_A, TP10 RS485_B, TP11 USB D+, TP12 USB D-. USB points are optional debug stubs and must be placed with extremely short branches at the MCU-side series-resistor path.

## Current schematic status

- 173 components and 123 nets.
- Electrical and passive ERC checks are clean.
- Components are assigned to logical functional groups for power, MCU, USB, debug, internal RS-485/HBUS, digital inputs, high-side outputs, relays, analog input and indication.
- Graphical schematic rearrangement into page-like visual modules remains pending because the available editing tools could not move symbols or redraw visual wire geometry.
- PCB placement, routing, mechanical Phoenix BC terminal selection and final thermal/5 A validation remain pending.
