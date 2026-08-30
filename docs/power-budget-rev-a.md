# Embla Rev A Power Budget

**Source:** Flux (2026-08-16)  
**Status:** Current load / protection budget for schematic Rev A

## Locked 24 V load basis

This budget covers Embla and the internal HBUS module-power allowance. A future external RS-485 communications expansion module is a separate PCB/load and must publish its own current budget; if powered through HBUS, its consumption is included within the existing 2 A downstream allowance rather than added as an Embla onboard load.

| Load | Provisional worst-case current |
|---|---:|
| DO1-DO4, four channels at 500 mA | 2.00 A |
| HBUS downstream allowance | 2.00 A |
| Embla electronics | 0.15 A |
| Relay coils / indicators | 0.10 A |
| **Concurrent total** | **4.25 A** |

## Shared input path

The corrected order is:

`+24 V terminal -> F1 provisional 5 A MINI fuse -> 24V_RAW -> Q1/U13 ideal diode -> 24V_PROTECTED -> D2 TVS and loads`

- `24V_IN`, `24V_RAW`, and `24V_PROTECTED` remain marked for 4.25 A operating / 5 A maximum design current.
- HBUS `24V_BUS` remains 2 A continuous.
- F1 is XFCN **XF-508PVS-B**, LCSC **C17700142** (EasyEDA MINI blade holder). Flux still has Littelfuse 178.6764.0001. Fit a separate **5 A, >=58 VDC MINI fuse**; exact fuse MPN remains a purchasing item.
- Locating the fuse before the ideal-diode stage means sustained downstream faults and a failed-short D2 can clear F1. Normal transient pulses should be clamped without opening F1.

## Corrected reverse-polarity solution

- Controller: **LM74700QDBVTQ1**, LCSC **C2653623**.
- Pass MOSFET: **NCEP0178AK**, LCSC **C216784**, 100 V N-channel TO-252.
- Q1 source connects to fused `24V_RAW`; drain/tab connects to `24V_PROTECTED`.
- U13 ANODE and EN connect to `24V_RAW`; CATHODE connects to `24V_PROTECTED`.
- C24 is 100 nF from VCAP to ANODE. Q1 maximum Ciss is 5.48 nF, so the datasheet `10 x Ciss` criterion requires 54.8 nF minimum.
- C25 is the required 22 nF / 100 V ANODE input bypass. Existing C10 is 220 nF / 100 V on the protected side, exceeding the 100 nF COUT minimum.

See [ADR 0006](../../../docs/decisions/0006-embla-ideal-diode-reverse-polarity.md).

## Worst-case MOSFET loss

NCEP0178AK datasheet maximum `RDS(on)` is 8.5 mΩ at `VGS = 10 V`.

| Current | Drop at 8.5 mΩ max | Conduction loss |
|---:|---:|---:|
| 4.25 A | 36.1 mV | 0.154 W |
| 5.00 A | 42.5 mV | 0.213 W |

A conservative sensitivity check at twice the 25°C maximum resistance gives 17 mΩ and **0.425 W at 5 A**. With `RθJC = 1.2°C/W`, junction-to-case rise is only 0.51°C at 0.425 W; board-to-ambient performance therefore dominates. The TO-252 drain tab must connect to a broad `24V_PROTECTED` copper area with thermal vias and final board temperature rise must be checked.

## Voltage and transient checks

- Normal input: 18-30 V, within U13 4-60 V operating range.
- Existing SMBJ33A D2: 33 V standoff, 36.7-42.2 V breakdown, 53.3 V maximum clamp at 11.3 A. This is below U13's 65 V ANODE absolute maximum and Q1's 100 V VDS rating.
- U13 drives approximately 13 V gate-to-source, below Q1's ±20 V VGS rating.
- Steady reverse connection at -30 V is within U13's -65 V ANODE rating.
- Worst steady reverse differential with protected output held at +30 V and input at -30 V is 60 V: below U13's 75 V CATHODE-to-ANODE rating and Q1's 100 V VDS rating.
- Startup initially charges output capacitance through Q1's body diode until the VCAP charge pump exceeds UVLO; Q1 body diode current rating is far above the board load, but final inrush is still governed by installed bulk capacitance and source impedance.
- U13 reverse-current detection turns Q1 off in less than 0.75 µs typical maximum specification.

## Residual constraints before production release

1. Provide substantial TO-252 drain copper and thermal vias, then verify temperature rise at 5 A on the final stackup.
2. Select and document the exact 5 A, >=58 VDC MINI fuse and verify its time-current curve against load inrush and fault energy.
3. Confirm final Phoenix terminal and legacy J2 ratings for 5 A continuous.
4. The design is checked for 18-30 V normal operation, -30 V steady reverse connection and the existing SMBJ33A positive transient clamp. Compliance with harsher ISO 7637 negative pulses would require a separately specified negative TVS network and is not claimed.
5. Recalculate the HBUS allocation if the future external RS-485 expansion module and other downstream modules together approach the 2 A internal-bus limit.

## Updated 3V3 indication load

| Added/retained 3V3 indication load | Worst-case current basis |
|---|---:|
| DI1-DI6 green LEDs, 6 x ~0.92 mA | 5.5 mA |
| DO1-DO4 and R1-R2 yellow LEDs, 6 x ~1.0 mA | 6.0 mA |
| RGB red/green/blue simultaneously full, ~0.93/0.98/0.98 mA | 2.9 mA |
| U14/U15 74HC14 quiescent, conservative 40 uA each | 0.08 mA |
| U16 PCA9633 operating supply current, datasheet maximum | 10.0 mA |
| Existing LED1 3V3 power indicator | 1.46 mA |
| Existing LED2 RS485 TX indicator, asserted | 1.46 mA |
| **Worst-case indication subsystem total** | **27.4 mA** |

The removed discrete LED3 status path previously consumed approximately 1.46 mA when on. Relative to that prior fully-on state, the new worst-case indication subsystem adds approximately **25.9 mA**; relative to the prior board with LED3 off, it adds approximately **24.4 mA**. This remains small against the 3V3 rail's 1 A design limit and does not require a regulator change. Typical current is lower because U16's operating current is below its 10 mA maximum and RGB PWM rarely drives all colors at full scale continuously.
