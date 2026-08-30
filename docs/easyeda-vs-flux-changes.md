# EasyEDA vs Flux — ändringar att skicka tillbaka

**Syfte:** När schemat ritas om i EasyEDA Pro, notera varje avvikelse mot Flux Rev A. Texten under **Till Flux** kan klistras in i Flux-tråden.

**Källa i Flux:** [volundplc-embla-rev-a](https://www.flux.ai/brunolundh/volundplc-embla-rev-a~5c)  
**Datum start:** 2026-08-16

Rita bara in **beslutade** avvikelser här. Ritfel som rättas *till* Flux (GPIO-etiketter, saknade TP, m.m.) hör inte hit.

---

## D3 — RS-485 A/B TVS (2026-08-16)

**Ark:** Internal RS-485 / HBUS  
**Beslut:** Byt del. Inte drop-in.

| | Flux | EasyEDA |
|---|------|---------|
| Designator | D3 | D3 (oförändrat) |
| MPN | SRDA3.3-6.TBT (Semtech) | **SM712-02HTG** (Littelfuse) |
| LCSC | C1975998 (6 st i lager) | **C172881** (~36 000 st) |
| Kapsel | SO-8 (`SOIC127P600X170-9N`) | **SOT-23** |
| Funktion | 6-kanal rail-clamp, VREF → `3V3` | 2-kanal RS-485 TVS, **ingen VREF** |

**Koppling EasyEDA**

| SM712 pin | Nät |
|-----------|-----|
| 1 | `RS485_A` |
| 2 | `RS485_B` |
| 3 | `0V` |

**Ta bort:** D3-pin VREF mot `3V3`. I/O 3–6 fanns bara på SRDA och används inte.

**Varför:** SRDA3.3-6 klämmer A/B mot 3V3-skenan (~0–4 V) och har i praktiken inget lager. SM712 är gjord för RS-485 (−7 V / +12 V), tre ben, JLCPCB-lager. HBUS är intern, men A/B ska ändå tåla RS-485 common-mode.

**Övervägdes, valdes inte:** C19829486 (TECH PUBLIC SRDA3.3-4DR2G, SOP-8, 4 kanaler). Samma *typ* som Flux (kläm mot 3V3) men annan pinout än SRDA3.3-6.

### Till Flux

```
Change D3 on the internal RS-485 / HBUS sheet.

Replace SRDA3.3-6.TBT (SO-8, LCSC C1975998) with Littelfuse SM712-02HTG
(SOT-23, LCSC C172881).

Reason: C1975998 has essentially no stock. SRDA3.3-6 is a 3.3 V rail-clamp
(VREF to 3V3), which limits A/B to about 0–4 V. SM712 is the usual RS-485
TVS (−7 V / +12 V) and is well stocked.

New connections:
- pin 1 → RS485_A
- pin 2 → RS485_B
- pin 3 → 0V (GND)

Remove D3 VREF to 3V3. Unused SRDA I/O 3–6 go away with the package change.
Keep designator D3. Do not use a 4-channel SRDA3.3-4 SOP-8 substitute
(e.g. C19829486): different pinout, still rail-clamps to 3V3.
```

---

## LED2 + R54 — RS-485 TX-indikator (2026-08-16)

**Ark:** Internal RS-485 / HBUS  
**Beslut:** Byt LED-färg/del och sänk serie motståndet. Kopplingen oförändrad (Q4 low-side från `RS485_DE`).

| | Flux | EasyEDA |
|---|------|---------|
| LED2 | SML-D13FWT86C, gulgrön 0603, C459722 | **XL-1608UBC-04**, blå 0603, **C965807** |
| R54 | 820 Ω (~1,5 mA vid Vf 2,1 V) | **220 Ω** (~1–3 mA vid Vf 2,7–3,1 V) |

**Koppling** (samma som Flux)

```
3V3 ── R54 220 Ω ── LED2 anod
                    LED2 katod ── Q4 drain
                    Q4 source ── 0V
                    Q4 gate ── RS485_DE
```

**Varför:** C459722 hade för dåligt lager i EasyEDA/LCSC-valet. Blå C965807 finns i stora mängder (~2 M). Vf är högre (2,7–3,3 V mot 2,1 V), så 820 Ω ger nästan ingen ström mot 3V3. 220 Ω ger ungefär samma indikatorström som originalet utan att gå nära 20 mA-max.

**Inte ändrat här (2026-08-16):** LED4–LED9 (DI) är fortfarande C459722 + 1,2 kΩ. LED1 + R53 byttes senare, se post 2026-08-24. R53 sitter på **power-arket** med LED1, inte på RS-485.

### Till Flux

```
Change LED2 and R54 on the internal RS-485 / HBUS sheet.

Replace LED2 SML-D13FWT86C (yellow-green 0603, LCSC C459722) with
XINGLIGHT XL-1608UBC-04 (blue 0603, LCSC C965807). Stock on C459722
was too thin; C965807 is well stocked.

Change R54 from 820 Ω to 220 Ω (0603). The blue LED Vf is ~2.7–3.3 V,
so 820 Ω from 3V3 is too weak. 220 Ω keeps indicator current around
1–3 mA. Leave Q4 (2N7002K) and RS485_DE gate drive unchanged.

Do not change LED4–LED9 in this step. LED1/R53 changed later (same blue LED, R53 220 Ω).
```

---

## RS-485-ark — avstämt, ingen Flux-ändring (2026-08-16)

EasyEDA Pro-omritningen av internal RS-485 / HBUS. Detta **matchar** Flux; skicka med så Flux inte “rättar” fel saker.

| Designator | Ark | Status |
|------------|-----|--------|
| **C13** | RS-485, 100 nF vid U5 `3V3`–`0V` | Ritades först som C4; **omdöpt till C13**. Samma del som Flux. Flux har ingen C4. |
| **J3** | HBUS **9 pin** | Oförändrad mot Flux: 1+2+7 = 0V, 3 = A, 4 = B, 5 = GPIO_X, 6 = GPIO_Y, 8+9 = 24V_BUS |
| **R53** | Power (LED1, nu 220 Ω) | Inte på RS-485. TX-LED är R54. |
| **U3** | Power (LMR36520) | Inte på RS-485. Transceiver är U5. |
| U5 | RS-485 | SN65HVD75DR = samma chip som Flux SN65HVD75D (DR = rulle) |
| Q4 gate | RS-485 | `RS485_DE` (ihop med U5 DE/~RE och R20), inte `RS485_TX` |

### Till Flux (hela RS-485-paketet)

Ett klipp för tråden: två BOM-byten + vad som ska lämnas.

```
RS-485 / HBUS sheet — EasyEDA redraw. Two real part changes, rest keep Flux.

CHANGE 1 — D3:
Replace SRDA3.3-6.TBT (SO-8, C1975998) with SM712-02HTG (SOT-23, C172881).
Pin 1 RS485_A, pin 2 RS485_B, pin 3 0V. Remove VREF to 3V3.

CHANGE 2 — LED2 and R54:
Replace LED2 SML-D13FWT86C (C459722) with XL-1608UBC-04 blue 0603 (C965807).
Change R54 from 820 Ω to 220 Ω. Q4 still driven from RS485_DE (not TX).

KEEP (do not change):
- U5 SN65HVD75, C13 100 nF at U5 VCC (3V3–0V). There is no C4 in this design.
- J3 9-pin HBUS: pins 1,2,7 = 0V; 3 = A; 4 = B; 5 = HBUS_GPIO_X; 6 = HBUS_GPIO_Y; 8,9 = 24V_BUS.
- R53 stays on the power sheet with LED1 (later: same C965807 as LED2, R53 220 Ω). U3 stays the LMR36520 buck. Neither belongs on RS-485.
- R19 120 Ω, R20 10 kΩ on DE, R57/R75 47 Ω, TP9/TP10.
```

---

## J1 — USB-C liggande (2026-08-17)

**Ark:** USB  
**Beslut:** Byt fot/mekanik. Samma USB 2.0-nät som Flux.

| | Flux | EasyEDA |
|---|------|---------|
| Designator | J1 | J1 |
| MPN | TYPE-C 16PLT-H10.0 (SHOU HAN) | **TYPE-C-31-M-12** (Korean Hroparts) |
| LCSC | C3151749 | **C165948** |
| Montering | Stående / vertical SMD | **Liggande / right-angle SMD** |

**Koppling oförändrad**

| J1 | Nät |
|----|-----|
| VBUS (A4B9, B4A9) | `USB_VBUS` |
| GND (A1B12, B1A12) | `0V` |
| DP1+DP2 | `USB_DP_CONN` |
| DN1+DN2 | `USB_DM_CONN` |
| CC1 / CC2 | `USB_CC1` / `USB_CC2` → R5/R6 5,1 kΩ → 0V |
| EH1–4 | `USB_SHIELD` → R9 0 Ω → 0V |
| SBU | NC |

U2, R3/R4 22 Ω till IO20/IO19, R7 **120 kΩ** + R8 100 kΩ till `USB_VBUS_SENSE` / IO21 oförändrade.

**Varför:** Stående H10-kontakt passar dåligt mot BC-fronten. C165948 är 16-pin USB 2.0, EasyEDA-bibliotek, stort LCSC-lager. VBUS är bara sense, inte kortmatning.

**PCB:** kantmontera J1. Skalbenen är korta på 1,6 mm; använd EH-hålen. U2 vid J1, R3/R4 vid ESP32.

### Till Flux

```
Change J1 on the USB sheet.

Replace SHOU HAN TYPE-C 16PLT-H10.0 (vertical SMD, LCSC C3151749)
with Korean Hroparts TYPE-C-31-M-12 (right-angle SMD, LCSC C165948).

Reason: horizontal receptacle for the BC 107,6 front panel. Same 16-pin
USB 2.0 function: VBUS detect only, D+/D-, CC1/CC2, GND, shield.

Keep the rest of the USB circuit:
- U2 USBLC6-2SC6
- R5/R6 5.1 kΩ CC pull-downs to 0V
- R3/R4 22 Ω to GPIO20 / GPIO19
- R7 120 kΩ and R8 100 kΩ VBUS divider to GPIO21
- R9 0 Ω shield to 0V
- SBU no-connect

GPIO map unchanged: IO19 USB D-, IO20 USB D+, IO21 VBUS sense,
IO9 remains DO2_CTRL.
```

---

## LED16 — RGB status (2026-08-19)

**Ark:** Watchdog / service  
**Beslut:** Byt LED. Samma common-anode-krets mot U16.

| | Flux | EasyEDA |
|---|------|---------|
| Designator | LED16 | LED16 |
| MPN | Kingbright APFA3010LSEKJ3ZGKQBC (sidvy 3010) | **XINGLIGHT XL-1615RGBC-RF** (toppvy 1615) |
| LCSC | C5278712 (~100 st) | **C965840** (~820 000 st) |
| Polaritet | Common anode, pin 2 → `3V3` | **Common anode**, pin 2 → `3V3` |

**Koppling oförändrad** (U16 PCA9633 sänker)

| LED16 | Nät |
|-------|-----|
| Pin 2 common anode | `3V3` |
| Pin 1 R | `RGB_RED_K` → R71 1,5 kΩ → `RGB_RED_SINK` → U16 LED0 |
| Pin 3 G | `RGB_GREEN_K` → R72 560 Ω → `RGB_GREEN_SINK` → U16 LED1 |
| Pin 4 B | `RGB_BLUE_K` → R70 560 Ω → `RGB_BLUE_SINK` → U16 LED2 |

U16, C28 100 nF, R73/R74 47 Ω, I2C-adress 0x62 oförändrade. Fot och pin-ordning är **inte** drop-in mot Kingbright 3010; använd EasyEDA-symbolen för C965840.

**Varför:** C5278712 har för dåligt lager. C965840 är common anode (krävs av PCA9633), EasyEDA-bibliotek, samma leverantör som LED2.

**PCB:** toppvy 1615, inte sidvy mot kortkant. Placera mot lock/hål i BC-höljet.

### Till Flux

```
Change LED16 on the watchdog / service sheet.

Replace Kingbright APFA3010LSEKJ3ZGKQBC (side-view 3010, LCSC C5278712)
with XINGLIGHT XL-1615RGBC-RF (top-view 1615, LCSC C965840).

Reason: C5278712 has essentially no stock. C965840 is common-anode,
EasyEDA-library, and well stocked. PCA9633 is an open-drain sink, so
keep common anode (pin 2 to 3V3). Footprint is not drop-in.

Keep the rest of the RGB circuit:
- U16 PCA9633TK,118 at 0x62
- C28 100 nF at U16 VDD
- R71 1.5 kΩ red, R72 560 Ω green, R70 560 Ω blue
- R73/R74 47 Ω on the I2C stub to U16
- U16 LED0/LED1/LED2 = red/green/blue; LED3 NC
```

---

## U6 — DO1–DO4 high-side (2026-08-23)

**Ark:** Outputs  
**Beslut:** Byt IC. Samma funktion, inte samma fot.

| | Flux | EasyEDA |
|---|------|---------|
| Designator | U6 | U6 (oförändrat) |
| MPN | ST VNI4140K-32 | **Infineon BTS724G** |
| LCSC | C222177 (slut) | **C82656** (stort lager) |
| Kapsel | PowerSSO-24 | **DSO-20** |
| Kanaler | 4 × 1 A (design 0,5 A) | 4 × high-side 24 V, mer än 0,5 A |
| Diagnostik | STAT1–STAT4, open drain | **ST1/2 + ST3/4**, open drain |

**Koppling EasyEDA (BTS724G)**

| Ben | Nät |
|-----|-----|
| Vbb (1, 10, 11, 12, 15, 16, 19, 20) | `24V_PROTECTED` |
| GND1/2 pin 2, GND3/4 pin 6 | `0V` |
| IN1 pin 3 | `DO1_CTRL` + R39 100 kΩ → `0V` |
| OUT1 pin 18 | `DO1` → J5 pin 2 |
| IN2 / OUT2 pin 5 / 17 | `DO2_CTRL` + R40, `DO2` |
| IN3 / OUT3 pin 7 / 14 | `DO3_CTRL` + R41, `DO3` |
| IN4 / OUT4 pin 9 / 13 | `DO4_CTRL` + R42, `DO4` |
| ST1/2 pin 4, ST3/4 pin 8 | båda → `DO_FAULT_N` + R50 10 kΩ → `3V3` → IO41 |

C21 100 nF och C22 10 µF / 50 V vid Vbb–`0V` oförändrade. U15/LED10–13 oförändrade.

**Varför:** C222177 är slut. VNI4140KTR-32 (C2150091) är samma kisel men bara ~8 st. BTS724G är 4-kanal 24 V high-side med strömbegränsning, kortslutnings- och termiskt skydd, aktiv-hög IN och open-drain-fel. Inte pin-kompatibel.

**Övervägdes, valdes inte:** C2150091 (samma fot, för tunt lager). C1556604 VNI4140K 0,6 A (samma fot, ~37 st).

**OBS:** ST går låg vid fel **och** vid öppen last i av-läge. Oansluten DO-kanal kan hålla `DO_FAULT_N` låg.

### Till Flux

```
Change U6 on the high-side outputs sheet.

Replace ST VNI4140K-32 (PowerSSO-24, LCSC C222177) with Infineon
BTS724G (DSO-20, LCSC C82656).

Reason: C222177 is out of stock. C2150091 (VNI4140KTR-32) is the
same 1 A die but only a handful of parts. BTS724G is a 4-channel
24 V protected high-side switch, well stocked. Not pin-compatible.

New connections:
- Vbb pins 1,10,11,12,15,16,19,20 → 24V_PROTECTED
- GND1/2 pin 2 and GND3/4 pin 6 → 0V
- IN1 pin 3 → DO1_CTRL (R39 100 kΩ to 0V); OUT1 pin 18 → DO1 / J5 pin 2
- IN2 pin 5 / OUT2 pin 17 → DO2_CTRL (R40) / DO2
- IN3 pin 7 / OUT3 pin 14 → DO3_CTRL (R41) / DO3
- IN4 pin 9 / OUT4 pin 13 → DO4_CTRL (R42) / DO4
- ST1/2 pin 4 and ST3/4 pin 8 → DO_FAULT_N (wire-OR, R50 10 kΩ to 3V3, ESP IO41)

Keep C21 100 nF and C22 10 µF at U6 Vbb. Keep U15 and LED10-13.
Keep 500 mA continuous / 2 A total design use.

ST is open-drain, low on fault and on open-load while off. An unused
open DO channel can hold DO_FAULT_N low.
```

---

## D10 / D4 — relä flyback (2026-08-23)

**Ark:** Outputs / relä  
**Beslut:** Byt del. Drop-in: samma SMA, samma 60 V / 1 A Schottky, samma koppling.

| | Flux | EasyEDA |
|---|------|---------|
| Designator | D10 (K1), D4 (K2) | oförändrat |
| MPN | PANJIT SS16W_R1_00001 | **LGE SS16** |
| LCSC | C268710 (slut) | **C432148** |
| Kapsel | SMA (DO-214AC) | SMA (DO-214AC) |

**Koppling** (samma som Flux)

| Ben | Nät D10 / D4 |
|-----|----------------|
| A (anod) | `RLY1_COIL_LOW` / `RLY2_COIL_LOW` (Q2/Q3 drain, spole −) |
| C (katod) | `24V_PROTECTED` |

**Varför:** C268710 är slut. C432148 är samma SS16-typ, SMA, ~2 500 i lager, EasyEDA-bibliotek.

**Övervägdes, valdes inte:** C727051 (TWGMC SS16, samma fot, reserv om C432148 tar slut).

### Till Flux

```
Change D10 and D4 (relay coil flyback).

Replace PANJIT SS16W_R1_00001 (SMA, LCSC C268710) with LGE SS16
(SMA, LCSC C432148).

Reason: C268710 is out of stock. C432148 is the same 60 V / 1 A
SMA Schottky and is stocked. Drop-in: keep designators, package,
and wiring.

Keep:
- D10 anode → RLY1_COIL_LOW (Q2 drain / K1 coil −)
- D4 anode → RLY2_COIL_LOW (Q3 drain / K2 coil −)
- both cathodes → 24V_PROTECTED

Do not flip polarity. Backup if C432148 goes OOS: C727051 (TWGMC SS16).
```

---

## LED1 + R53 — 3V3 power-indikator (2026-08-24)

**Ark:** Power  
**Beslut:** Samma LED som LED2, så C965807 räcker till båda. Sänk R53 som R54.

| | Flux | EasyEDA |
|---|------|---------|
| LED1 | SML-D13FWT86C, gulgrön 0603, C459722 | **XL-1608UBC-04**, blå 0603, **C965807** |
| R53 | 820 Ω | **220 Ω** |

**Koppling** (samma som Flux)

```
3V3 ── R53 220 Ω ── LED1 anod
                    LED1 katod ── 0V
```

Ingen GPIO, ingen transistor. Lyser så länge 3V3 finns.

**Varför:** C459722 bara för LED1 tvingar en 100-pack för en diod. LED2 är redan C965807; samma del och samma 220 Ω mot 3V3.

**Inte ändrat:** LED4–LED9 (DI, grön C459722 + 1,2 kΩ).

### Till Flux

```
Change LED1 and R53 on the power sheet.

Replace LED1 SML-D13FWT86C (yellow-green 0603, LCSC C459722) with
XINGLIGHT XL-1608UBC-04 (blue 0603, LCSC C965807), same part as LED2.

Change R53 from 820 Ω to 220 Ω (0603). Same reason as R54: blue Vf
is ~2.7–3.3 V, so 820 Ω from 3V3 is too weak.

Keep the wiring: 3V3 → R53 → LED1 anode, LED1 cathode → 0V.
Do not add a transistor. Do not change LED4–LED9 in this step.
```

---

## C11 — U3 bootstrap (2026-08-24)

**Ark:** Power  
**Beslut:** Samma 100 nF som övriga bypass, 0603 istället för Flux 0805.

| | Flux | EasyEDA |
|---|------|---------|
| Designator | C11 | C11 |
| Värde | 100 nF | 100 nF |
| Kapsel | 0805 (utan LCSC) | **0603, C14663** (YAGEO CC0603KRX7R9BB104, 50 V X7R) |

**Koppling** (samma som Flux): U3 BOOT – C11 – U3 SW.

**Varför:** C14663 är redan C1 och övriga 100 nF. Bootstrap ser bara ~5 V (BOOT mot SW). 50 V 0603 räcker; sätt tight vid U3.

**Inte ändrat här:** C12 LCSC, se post C12.

### Till Flux

```
Change C11 on the power / buck sheet.

Replace the generic 100 nF 0805 bootstrap cap with YAGEO
CC0603KRX7R9BB104 (0603, 100 nF 50 V X7R, LCSC C14663), same part
as C1 and the other 100 nF bypass caps.

Keep wiring: U3 BOOT — C11 — U3 SW. Place close to the IC.
```

---

## C12 — U3 VCC (2026-08-24)

**Ark:** Power  
**Beslut:** Samma 1 µF som C3.

| | Flux | EasyEDA |
|---|------|---------|
| Designator | C12 | C12 |
| Värde | 1 µF, 0603, 16 V i BOM-text | **1 µF / 25 V X7R 0603, C106858** |
| MPN | (utan LCSC) | YAGEO **CC0603KRX7R8BB105** (samma som C3) |

**Koppling** (samma som Flux): U3 VCC – C12 – `0V`. Ingen last på VCC.

**Varför:** Flux hade inget C-nummer. C106858 är redan C3; VCC är 5 V.

### Till Flux

```
Change C12 on the power / buck sheet.

Assign YAGEO CC0603KRX7R8BB105 (1 µF 25 V X7R 0603, LCSC C106858),
same part as C3 (ESP_EN timing cap).

Keep wiring: U3 VCC — C12 — 0V. No LED or other load on VCC.
```

---

## R13 — U3 FB-delare (2026-08-24)

**Ark:** Power  
**Beslut:** 43,2 kΩ istället för 43,5 kΩ. 43,5 kΩ finns i praktiken inte på LCSC.

| | Flux | EasyEDA |
|---|------|---------|
| Designator | R13 | R13 |
| Värde | 43,5 kΩ 1 % 0603 | **43,2 kΩ 1 % 0603** |
| LCSC | (ingen) | **C23053** (UNI-ROYAL 0603WAF4322T5E) |
| 3V3 med R12 = 100 kΩ | 3,299 V | **3,315 V** |

**Koppling** (samma som Flux): U3 FB – R13 – `0V`. R12 100 kΩ 3V3 → FB oförändrad.

**Varför:** 43,5 kΩ är inte E96. TI:s 3,3 V-exempel är 100 k / 43,2 k. C23053 har lager. 3,315 V är inom ESP32 3V3.

### Till Flux

```
Change R13 on the power / buck sheet.

Replace 43.5 kΩ 1% 0603 with 43.2 kΩ 1% 0603, LCSC C23053
(UNI-ROYAL 0603WAF4322T5E).

Reason: 43.5 kΩ is not a normal E96 value and is not stocked on LCSC.
43.2 kΩ is the TI 3.3 V example (VREF 1.0 V, R12 = 100 kΩ → 3.315 V).
Flux 43.5 kΩ would have been 3.299 V. Keep R12 100 kΩ.
Keep wiring: U3 FB — R13 — 0V.
```

---

## F1 — säkringshållare (2026-08-24)

**Ark:** Power  
**Beslut:** LCSC-hållare som tar MINI-blad. Inte samma MPN som Flux.

| | Flux | EasyEDA |
|---|------|---------|
| Designator | F1 | F1 |
| MPN | Littelfuse **178.6764.0001** (MINI FL1, PCB) | XFCN **XF-508PVS-B** |
| LCSC | (ingen) | **C17700142** |
| Typ | MINI-bladhållare | MINI-bladhållare, SMD |

**Koppling** (samma som Flux): J2/`24V_IN` → F1 → `24V_RAW`. Säkring i hållaren: 5 A MINI, ≥58 V DC (MPN öppen).

**Varför:** 178.6764.0001 saknas i LCSC. C17700142 är densamma typen som tidig EasyEDA-review, lager, EasyEDA-fot. Hållaren är 15 A; säkringen är 5 A.

### Till Flux

```
Change F1 on the power sheet.

Replace Littelfuse 178.6764.0001 (no LCSC) with XFCN XF-508PVS-B
(SMD MINI blade holder, LCSC C17700142).

Reason: 178.6764.0001 is not in the LCSC library. C17700142 is a
MINI blade holder with stock and an EasyEDA footprint.

Keep: input → F1 → 24V_RAW → Q1/U13. Fit a separate 5 A, >=58 VDC
MINI fuse in the holder. Exact fuse MPN still open.
```

---

## C10 — 24V_PROTECTED bypass (2026-08-24)

**Ark:** Power  
**Beslut:** Samma 220 nF / 100 V 0805, med LCSC.

| | Flux | EasyEDA |
|---|------|---------|
| Designator | C10 | C10 |
| Värde | 220 nF / 100 V, 0805 (utan LCSC) | **220 nF / 100 V X7R 0805, C307542** |
| MPN | (ingen) | Samsung **CL21B224KCFSFNE** |

**Koppling** (samma som Flux): `24V_PROTECTED` – C10 – `0V` (LM74700 COUT, också HF vid U3 VIN).

**Varför:** Flux hade inget C-nummer. 100 V krävs (D2 klämmer ~53 V). Inte C14663 (50 V) och inte C5378 (220 nF / 50 V).

### Till Flux

```
Change C10 on the power sheet.

Assign Samsung CL21B224KCFSFNE (220 nF 100 V X7R 0805, LCSC C307542).

Keep wiring: 24V_PROTECTED — C10 — 0V. Do not use a 50 V 220 nF
(e.g. C5378) or the 50 V 100 nF C14663 here.
```

---

## J4 pin 8 — fält-+24 V ut, inte matning in (2026-08-25)

**Ark:** Digital inputs (J4) + power (J2)  
**Beslut:** Koppla J4 pin 8 till `24V_PROTECTED`, inte `24V_IN`. Endast **J2** matar kortet.

| | Flux | EasyEDA (beslut) |
|---|------|------------------|
| J2 pin 1 | `24V_IN` → F1 → `24V_RAW` | Oförändrat — **enda matningsingång** |
| J4 pin 8 | `24V_IN` (parallell med J2) | **`24V_PROTECTED`** — fältuttag för sensorer |
| J4 pin 1 / 9 | `0V` | Oförändrat |
| Terminalordning | `0V, DI1…DI6, +24V input, 0V` | Samma **fysiska ordning**; pin 8 är **+24 V ut**, inte in |

**Koppling EasyEDA**

```
J2 (+) ── 24V_IN ── F1 ── 24V_RAW ── Q1/U13 ── 24V_PROTECTED
                                                      │
J4 pin 8 (+24 V fält) ←───────────────────────────────┘
J4 pin 1/9 ── 0V
```

**Typiskt fältkabel (PNP / extern 2-tråds)**

```
J4 pin 8 (+24V) ── sensor ── J4 pin 2–7 (DIx) ── J4 pin 1 eller 9 (0V)
```

**Varför:** Flux parallellkopplade J4 pin 8 med J2 på `24V_IN`, vilket ger två matningsingångar och förvillar pin 8 som “+24V input”. Avsikten är att pin 8 ska vara **+24 V-källa ut** till fältet (sensorer m.m.) från det skyddade nätet, medan **J2** är den dedikerade kortmatningen. DI3–DI6 kan fortfarande matas internt via optokopplaren; pin 8 underlättar PNP/extern kablage på samma terminalremsa.

**Ström:** Dimensionera pin 8/spår för **fält-DI-matning** (sensorloopar), inte hela kortets 5 A-ingång.

### Till Flux

```
Change J4 pin 8 on the digital-input / terminal-block sheet.

Disconnect J4 pin 8 from 24V_IN. Connect J4 pin 8 to 24V_PROTECTED instead.

Keep J2 as the sole board power input:
  J2 (+) → 24V_IN → F1 → 24V_RAW → ideal diode → 24V_PROTECTED

Intent: J4 pin 8 is a field +24 V distribution tap for sensors and similar
loads on the DI terminal strip — not a second power input paralleled with J2.

Keep the locked terminal order (pins 1–9):
  0V, DI1, DI2, DI3, DI4, DI5, DI6, +24V field, 0V
Rename the pin-8 net label from "+24V input" to "+24V field" or equivalent.

Do not connect J4 pin 8 to 24V_RAW or 24V_IN.
```

---

## R11 — 2512 0 Ω HBUS-länk (2026-08-25)

**Ark:** Power  
**Beslut:** Byt R11 från **0603** till **2512** 0 Ω. Flux avser redan 2512 / 3 A; EasyEDA hade felaktigt 0603.

| | Flux (avsikt) | EasyEDA (före) | EasyEDA (beslut) |
|---|---------------|----------------|------------------|
| Designator | R11 | R11 | R11 |
| Värde | 0 Ω | 0 Ω | 0 Ω |
| Kapsel | **2512** (`SMD_2512_6332Metric`) | 0603 (fel) | **2512** |
| LCSC | (ingen angiven) | — | **C2907567** (FOJAN **FRC2512P000 TS**, 0 Ω 1 W 2512) |
| Funktion | Länk `24V_PROTECTED` ↔ `24V_BUS` | Samma | Samma |

**Koppling** (oförändrad)

```
24V_PROTECTED ── R11 ── 24V_BUS ── J3 pin 8+9 (HBUS)
```

Lokal last (DO, relä, buck, DI-kretsar) sitter **direkt** på `24V_PROTECTED` — **inte** genom R11.

**Varför:** R11 är en net-separerande 0 Ω-jumper till HBUS (2 A kontinuerlig budget), med TP8 på bussen. 0603 0 Ω klarar inte 2 A HBUS säkert; Flux BOM anger 2512 och 3 A. Alternativ på sikt: direkt koppar / net-tie om HBUS-separation inte behövs — tills dess ska länken vara 2512.

**PCB:** Bred `24V_PROTECTED`- och `24V_BUS`-koppar; R11 nära förgreningen mot J3.

### Till Flux

```
Change R11 on the power sheet.

Set R11 to 0 Ω in package 2512 (SMD_2512_6332Metric), not 0603.
Flux BOM already describes a 3 A rated 0-ohm bus link; EasyEDA was drawn
with the wrong 0603 footprint.

Keep wiring:
  24V_PROTECTED — R11 — 24V_BUS — J3 pins 8 and 9

R11 only feeds the HBUS 24V_BUS net (2 A continuous design budget).
All other 24 V loads remain on 24V_PROTECTED without passing through R11.

Assign LCSC C2907567 (FOJAN FRC2512P000 TS, 2512 0 Ω 1 W) for assembly.
EasyEDA Pro selection confirmed 2026-08-25.
```

---

## Mall för nästa ändring

```
## <designator> — <kort titel> (YYYY-MM-DD)

| | Flux | EasyEDA |
|---|------|---------|
| … | … | … |

**Varför:** …

### Till Flux
```
…
```
```
