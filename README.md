<div align="center">

# GrowHub - Vertical Garden

<p>
  <img src="./Documentation/3Fl_GrowHub.png" width="40%" height="450">
  <img src="./Documentation/PCB_Ass_GrowHub.png" width="40%" height="450">
</p>

### _A highly efficient vertical plant growing garden with AI controlls for user-free handling experience._ 
  
</div>

---

# Overview

***GrowHub - Vertical Garden***

A sophisticated way of growing whatever kind of plant (only legal ones :}) from your living room, balcony, even your bedroom or wherever you want!

The idea of the project is to have a care-free environment where the user only monitors his plants from the website and we the developers are resposnible for making everything functional for healthy and low-cost plant growing.

It is a modular garden capable of supplying 1-3 floors of growing area split between 8 tiles per floor!!!

With a good team we managed to split the 4 main segments of this project accordingly which are: PCB and electrical construction, mechanical functioning of the project, server control, User-friendly and work-free experience for growers.

---

# Motivation

In todays world a lot more people are living in flats and with the constant inflation plus the enforcment of consuming lab products a lot of people are getting restrained of consuming real, healthy and natural food.

The soil is constantly polluted due to new construction working and the constant droughts are limiting the farmers to produce enough single-ingredient food for the families in the metropolitan cities.

With those issues on mind me and my friend have come up with an idea to revolutionize the way people are getting natural ingreidents in their households.

The main goals that we want to achieve are the following:

- User-friendly and work-free experience for anyone having this product
- Highly efficiency for growing plants
- Healthy environment for both the plants and users

A lot of working skills are required for this project to succeed so i hope you understand our issues with shipping functional projects in Week 1.

---

# BOM

CSV version: [BOM.csv](BOM.csv)

*Some modules are dependant based on the amount of floors accounted in the project (1-3)

_Everything is calculated for the highest amount of floors - 3_

_M = main board (×1) · F = floor board (×3) · Qty = M + 3 × F. Capacitors with no voltage listed sit on ≤ 5 V nets. Resistors are 1 % thick film, 0603 = 0.1 W, unless noted. DNP footprints and test pads are not listed._

| Designator | Function | Part | Package | Qty (3 floors) | Unit (USD) | Total (USD) | Link |
|---|---|---|---|---:|---:|---:|---|
| M: U6 | MCU module, Wi-Fi/BLE (16 MB flash, 8 MB PSRAM, U.FL antenna) | ESP32-S3-WROOM-1U-N16R8 | SMD module | 1 | $6.90 | $6.90 | [Mouser](https://www.mouser.com/en/ProductDetail/Espressif-Systems/ESP32-S3-WROOM-1U-N16R8?qs=Li%252BoUPsLEns6V0Pr5KRJtw%3D%3D) |
| M: U1 | USB D+/D− ESD protection | USBLC6-2P6 | SOT-666 | 1 | $0.65 | $0.65 | [Mouser](https://www.mouser.com/en/ProductDetail/STMicroelectronics/USBLC6-2P6?qs=6ARB0lp6jlViGcbUSvj1Mw%3D%3D) |
| M: U2 | Ambient light sensor | VEML7700-TT | SMD, 4-pin | 1 | $1.35 | $1.35 | [Mouser](https://www.mouser.com/en/ProductDetail/Vishay-Semiconductors/VEML7700-TT?qs=BcfjnG7NVaXdL6DJFdWbdw%3D%3D) |
| M: U3 | Load-cell ADC (tank mass) | NAU7802SGI | SOIC-16 | 1 | $1.87 | $1.87 | [Mouser](https://www.mouser.com/en/ProductDetail/Nuvoton/NAU7802SGI?qs=A6eO%252BMLsxmSrxisJRahwRQ%3D%3D) |
| M: U4 | Valve rail switch, current-limited | TPS27S100BPWPR | HTSSOP-14 | 1 | $3.04 | $3.04 | [Mouser](https://www.mouser.com/en/ProductDetail/Texas-Instruments/TPS27S100BPWPR?qs=0lQeLiL1qyaF4011Zes0Yg%3D%3D) |
| M: U5, U7, U9 | Floor-cable I²C buffers | PCA9600DPZ | TSSOP-8 | 3 | $6.80 | $20.40 | [Mouser](https://www.mouser.com/en/ProductDetail/NXP-Semiconductors/PCA9600DPZ?qs=Li%252BoUPsLEnu5vr2lXlgE1A%3D%3D) |
| M: U8 | Surge stopper + reverse blocking | LTC4364IS-2#PBF | SOIC-16 | 1 | $14.82 | $14.82 | [Mouser](https://www.mouser.com/en/ProductDetail/Analog-Devices/LTC4364IS-2PBF?qs=hVkxg5c3xu9riE%252B4zWkG8g%3D%3D) |
| M: U10 | Buck, 24 V → 5 V | LMR33630ADDA | HSOP-8 (exposed pad) | 1 | $3.67 | $3.67 | [Mouser](https://www.mouser.com/en/ProductDetail/Texas-Instruments/LMR33630ADDA?qs=r5DSvlrkXmL3yj62Sna%2FpQ%3D%3D) |
| M: U11 | Input current / power monitor | INA226AIDGSR | VSSOP-10 | 1 | $2.75 | $2.75 | [Mouser](https://www.mouser.com/en/ProductDetail/Texas-Instruments/INA226AIDGSR?qs=tQG3bEuiOZD4quG3egR36g%3D%3D) |
| M: U12 | Floor bus switch (I²C mux) | TCA9548APWR | TSSOP-24 | 1 | $1.65 | $1.65 | [Mouser](https://www.mouser.com/en/ProductDetail/Texas-Instruments/TCA9548APWR?qs=sGAEpiMZZMutXGli8Ay4kHAf4%2FN1WW693xDAZd3LyqA%3D) |
| F: U13 | Temperature & humidity (PTFE filter membrane) | SHT40I-AD1F-R2 | DFN-4, 1.5 × 1.5 mm | 3 | $3.06 | $9.18 | [Mouser](https://www.mouser.com/ProductDetail/Sensirion/SHT40I-AD1F-R2?qs=rQFj71Wb1eVYLTRlLwJKVQ%3D%3D) |
| F: U14, U17 | 3.3 V LDOs: logic (U17), switched sensor rail (U14) | TPS7A2033PDBVR | SOT-23-5 | 6 | $0.37 | $2.22 | [Mouser](https://www.mouser.com/en/ProductDetail/Texas-Instruments/TPS7A2033PDBVR?qs=hd1VzrDQEGjk%2FOBnRfKB4A%3D%3D) |
| F: U16 | Tray-electrode ADC | ADS1115IDGSR | VSSOP-10 | 3 | $5.19 | $15.57 | [Mouser](https://www.mouser.com/en/ProductDetail/Texas-Instruments/ADS1115IDGSR?qs=IK5e5L0zOXjKCJoVMhYO%2FQ%3D%3D) |
| F: U18 | Floor ID (1-Wire EEPROM) | DS28E07Q+T | TDFN-6, 3 × 3 mm | 3 | $2.31 | $6.93 | [Mouser](https://www.mouser.com/ProductDetail/Maxim-Integrated/DS28E07Q+T?qs=kmv/Ww32SUN5PBVtaB9uEw%3D%3D) |
| F: U19 | PWM: 4 LED channels + tray excitation | PCA9685BS,118 | HVQFN-28, 6 × 6 mm, exposed pad | 3 | $4.62 | $13.86 | [Mouser](https://www.mouser.com/c/?q=PCA9685BS%2C118) |
| F: U20 | Floor-end cable buffer | P82B96TD,118 (NXP) | SOIC-8 | 3 | $6.15 | $18.45 | [Mouser](https://www.mouser.com/ProductDetail/NXP-Semiconductors/P82B96TD118/?qs=LOCUfHb8d9vV76HkGf93IA%3D%3D) |
| M: C11 | Load-cell ADC, VIN2P–VIN2N | C0603C331J5GACTU (330 pF, 50 V, C0G) | 0603 | 1 | $0.11 | $0.11 | [Mouser](https://www.mouser.com/c/?q=C0603C331J5GACTU) |
| M: C19 | Valve current-monitor filter | 06031F102K4T2A (1 nF, 100 V, X8R) | 0603 | 1 | $0.19 | $0.19 | [Mouser](https://www.mouser.com/en/ProductDetail/KYOCERA-AVX/06031F102K4T2A?qs=%252BdQmOuGyFcFZxL9GWikwcQ%3D%3D) |
| M: C24 | Valve-switch input, 24 V | C0603C472K5RACTU (4.7 nF, 50 V, X7R) | 0603 | 1 | $0.11 | $0.11 | [Mouser](https://www.mouser.com/c/?q=C0603C472K5RACTU) |
| M: C4, C6, C16, C18, C20, C57<br>F: C56, C64 | ADC / input filters | C0603C103K5RACTU (10 nF, 50 V, X7R) | 0603 | 12 | $0.068 | $0.82 | [Mouser](https://www.mouser.com/c/?q=C0603C103K5RACTU) |
| M: C25 | Valve rail output, 24 V | C0603C223K5RACTU (22 nF, 50 V, X7R) | 0603 | 1 | $0.12 | $0.12 | [Mouser](https://www.mouser.com/c/?q=C0603C223K5RACTU) |
| M: C13, C34, C40 | IO0 boot RC (C13), surge-stopper timer (C34), gate RC (C40) | C0603C473K1RACTU (47 nF, 100 V, X7R) | 0603 | 3 | $0.51 | $1.53 | [Mouser](https://www.mouser.com/c/?q=C0603C473K1RACTU) |
| M: C1, C5, C7, C10, C12, C15, C17, C22, C26–C28, C35, C37, C47–C50, C79–C81, C83, C84<br>F: C58, C59, C68, C70, C72, C77, C78, C85 | Decoupling, incl. the 24 V rails | C0603C104K5RACTU (100 nF, 50 V, X7R) | 0603 | 46 | $0.09 | $4.14 | [Mouser](https://www.mouser.com/c/?q=C0603C104K5RACTU) |
| M: C30, C43 | VIN / surge-stopper supply | C0805C104K1RACTU (100 nF, 100 V, X7R) | 0805 | 2 | $0.32 | $0.64 | [Mouser](https://www.mouser.com/c/?q=C0805C104K1RACTU) |
| M: C23, C32, C45 | Buck / valve-switch input caps | C0603C224K5RACTU (220 nF, 50 V, X7R) | 0603 | 3 | $0.44 | $1.32 | [Mouser](https://www.mouser.com/c/?q=C0603C224K5RACTU) |
| M: C2, C9, C14, C33, C46<br>F: C55, C60, C65, C67, C69, C71 | Decoupling / regulator VCC | C1608X7R1H105K080AB (1 µF, 50 V, X7R) | 0603 | 23 | $0.141 | $3.24 | [Mouser](https://www.mouser.com/c/?q=C1608X7R1H105K080AB) |
| F: C75, C76 | Floor 24 V entry | C0805C105K5RACTU (1 µF, 50 V, X7R) | 0805 | 6 | $0.66 | $3.96 | [Mouser](https://www.mouser.com/c/?q=C0805C105K5RACTU) |
| M: C31 | 5 V buck input, 24 V | C1210C475K5RACTU (4.7 µF, 50 V, X7R) | 1210 | 1 | $1.27 | $1.27 | [Mouser](https://www.mouser.com/c/?q=C1210C475K5RACTU) |
| M: C8, C44<br>F: C21 | Bulk, 3.3 / 5 V | C2012X7S1E106K125AE (10 µF, 25 V, X7S) | 0805 | 5 | $0.81 | $4.05 | [Mouser](https://www.mouser.com/c/?q=C2012X7S1E106K125AE) |
| M: C82 | Bulk, debug LEDs (5 V) | C1206C106K3RACTU (10 µF, 25 V, X7R) | 1206 | 1 | $1.63 | $1.63 | [Mouser](https://www.mouser.com/c/?q=C1206C106K3RACTU) |
| M: C29 | 5 V buck input, 24 V | C1210C106K5RACTU (10 µF, 50 V, X7R) | 1210 | 1 | $1.92 | $1.92 | [Mouser](https://www.mouser.com/c/?q=C1210C106K5RACTU) |
| M: C3, C38, C39, C41, C42, C51–C54 | Buck outputs, 3.3 / 5 V | CL31A226KAHNNNE (22 µF, 25 V, X5R) | 1206 | 9 | $0.81 | $7.29 | [Mouser](https://www.mouser.com/c/?q=CL31A226KAHNNNE) |
| M: C36<br>F: C73, C74 | Bulk, 24 V rail | MAL215097102E3 (220 µF, 50 V, 150 CRZ) | SMD can, 10 × 10 mm base, 17 mm tall | 7 | $2.63 | $18.41 | [Mouser](https://www.mouser.com/en/ProductDetail/Vishay-BC-Components/MAL215097102E3?qs=qmStTZH4TznNa7zgwdGJWg%3D%3D) |
| M: D1, D2, D5–D7, D17, D18, D39, D40, D42, D43<br>F: D24–D26, D45 | ESD, 3.3 V lines (load cell, leak, float, tray, OE, nRESET) | ESD5Z3.3T1G | SOD-523 | 23 | $0.144 | $3.31 | [Mouser](https://www.mouser.com/en/ProductDetail/onsemi/ESD5Z3.3T1G?qs=OSf9jACorvaH3Y8oRWEcuQ%3D%3D) |
| M: D3<br>F: D30, D31 | Pump flyback (D3), LED channel flybacks (D30, D31) | B360A-13-F (60 V, 3 A) | SMA (DO-214AC) | 7 | $0.54 | $3.78 | [Mouser](https://www.mouser.com/ProductDetail/Diodes-Incorporated/B360A-13-F?qs=sVoUGXYOGv3xoCWNHVb4bA%3D%3D) |
| M: D4, D37, D38 | Debug LEDs | Adafruit 1655 (SK6812 5050, 10-pack) | 5050 | 3 | $4.50 / 10-pack | $4.50 | [Mouser](https://www.mouser.com/ProductDetail/Adafruit/1655/?qs=GURawfaeGuATdkjqVQs49g%3D%3D) |
| M: D8, D9, D13, D14, D19, D20, D22, D41, D44<br>F: D27–D29 | ESD, 5 V cable lines (I²C, 1-Wire) | ESD5Z6.0T1G | SOD-523 | 18 | $0.096 | $1.73 | [Mouser](https://www.mouser.com/en/ProductDetail/onsemi/ESD5Z6.0T1G?qs=OSf9jACorvYUyIPFpvnErQ%3D%3D) |
| M: D16, D34–D36 | Valve flybacks (D34–D36), 5 V → 24 V reverse diode (D16) | SS16 (Taiwan Semi, 60 V, 1 A) | SMA (DO-214AC) | 4 | $0.36 | $1.44 | [Mouser](https://www.mouser.com/en/ProductDetail/Taiwan-Semiconductor/SS16?qs=JV7lzlMm3yJVXqornbcQQA%3D%3D) |
| M: D21 | Surge-stopper gate network | 1N4148W (Diotec) | SOD-123F | 1 | $0.10 | $0.10 | [Mouser](https://www.mouser.com/en/ProductDetail/Diotec-Semiconductor/1N4148W?qs=OlC7AqGiEDmsbkbAeXQtXg%3D%3D) |
| M: D23 | Input TVS | SMBJ33A (Semtech) | SMB (DO-214AA) | 1 | $0.77 | $0.77 | [Mouser](https://www.mouser.com/en/ProductDetail/Semtech/SMBJ33A?qs=jcD%2FCkGBYeN%2FjSJFT7pReg%3D%3D) |
| M: Z1, Z2 | M1/M2 gate–source Zeners (15 V) | DDZ9702T-7 | SOD-523 | 2 | $0.44 | $0.88 | [Mouser](https://www.mouser.com/ProductDetail/Diodes-Incorporated/DDZ9702T-7?qs=mQbszxtPdlMoNc/zXqSxWA%3D%3D) |
| M: F1 | Pump fuse, 3 A slow-blow | 0454003.MR (Littelfuse NANO2 454, 125 V) | NANO2, 6.1 × 2.69 mm | 1 | $2.25 | $2.25 | [Mouser](https://www.mouser.com/c/?q=0454003.MR) |
| F: FB1 | Sensor-rail filter | BLM18PG221SN1D (220 Ω @ 100 MHz, 1.4 A) | 0603 | 3 | $0.14 | $0.42 | [Mouser](https://www.mouser.com/ProductDetail/Murata-Electronics/BLM18PG221SN1D?qs=uSeJpk%2F8In3JS43lpC2ejg%3D%3D) |
| M: IC1<br>F: U15 | 5 V drivers: LED data + pump gate (M), LED gates (F) | 74AHCT125D,118 | SOIC-14 | 4 | $0.38 | $1.52 | [Mouser](https://www.mouser.com/en/ProductDetail/Nexperia/74AHCT125D118?qs=P62ublwmbi8WxHlonNNcrA%3D%3D) |
| M: J1 | USB-C, programming / console | TE 2495155-1 | USB-C receptacle | 1 | $2.25 | $2.25 | [Mouser](https://www.mouser.com/en/ProductDetail/TE-Connectivity/2495155-1?qs=2FehpBK1j95l8dIFdQH6Ww%3D%3D) |
| M: J2 | Pump | Molex 43650-0400 | THT, 1×4, 3.00 mm, right-angle | 1 | $1.18 | $1.18 | [Mouser](https://www.mouser.com/en/ProductDetail/Molex/43650-0400?qs=A%252B%2FNCR0PvNV09lp6LzdRYg%3D%3D) |
| F: J3 | Light plate (24 V + CH1–CH4) | Molex 43650-0501 | THT, 1×5, 3.00 mm, right-angle | 3 | $2.27 | $6.81 | [Mouser](https://www.mouser.com/c/?q=43650-0501) |
| M: J4, J14, J15<br>F: J6 | Floor cable, main ↔ floor | Molex 43045-1213 | THT, 2×6, 3.00 mm, vertical | 6 | $3.08 | $18.48 | [Mouser](https://www.mouser.com/en/ProductDetail/Molex/43045-1213?qs=359VwiUTsp0cSsT%2FR1N%2Feg%3D%3D) |
| M: J5 | 24 V adapter input | Kycon KPJX-4S | 4-pin power DIN | 1 | $1.69 | $1.69 | [Mouser](https://www.mouser.com/en/ProductDetail/Kycon/KPJX-4S?qs=PGF6ObTbUZ1PHc9As62%2FZQ%3D%3D) |
| M: J8–J10 | Valves V1–V3 | Amphenol G88MPB02002C1EU | THT, 1×2, 3.00 mm, right-angle | 3 | $0.78 | $2.34 | [Mouser](https://www.mouser.com/en/ProductDetail/Amphenol-Commercial-Products/G88MPB02002C1EU?qs=%252BRAvXJslkuDOP%2FIlLZvKQA%3D%3D) |
| M: J11 | Load cell | JST B5B-PH-K-S-GW | THT, 1×5, 2.00 mm, vertical | 1 | $0.69 | $0.69 | [Mouser](https://www.mouser.com/en/ProductDetail/JST-Commercial/B5B-PH-K-S-GW?qs=cIziFXvMxOWNYlDdZstBdA%3D%3D) |
| M: J12, J13<br>F: J7 | Leak electrode (J12), float switch (J13), tray electrode (J7) | JST B2B-PH-K-M(LF)(SN) | THT, 1×2, 2.00 mm, vertical | 5 | $0.19 | $0.95 | [Mouser](https://www.mouser.com/en/ProductDetail/JST-Commercial/B2B-PH-K-MLFSN?qs=QpmGXVUTftFtjXkolasBkg%3D%3D) |
| F: J20 | Spectral light sensor | Adafruit 4698 (AS7341 breakout) | Breakout on 1×6 header | 3 | $18.95 | $56.85 | [Mouser](https://www.mouser.com/ProductDetail/Adafruit/4698?qs=DPoM0jnrROVDX4DJc6qcFQ%3D%3D) |
| M: L1 | 5 V buck inductor | Coilcraft XAL1010-822MED (8.2 µH) | SMD (XAL1010) | 1 | $5.11 | $5.11 | [Mouser](https://www.mouser.com/en/ProductDetail/Coilcraft/XAL1010-822MED?qs=zCSbvcPd3pba7AVSEX0Sqw%3D%3D) |
| M: L2 | 3.3 V buck inductor | Coilcraft XAL7070-682MEC (6.8 µH) | SMD (XAL7070) | 1 | $3.06 | $3.06 | [Mouser](https://www.mouser.com/en/ProductDetail/Coilcraft/XAL7070-682MEC?qs=zCSbvcPd3pZMktES6ULAbA%3D%3D) |
| M: PS1 | Buck, 5 V → 3.3 V | LMR33610ADDAR | HSOP-8 (exposed pad) | 1 | $2.39 | $2.39 | [Mouser](https://www.mouser.com/en/ProductDetail/Texas-Instruments/LMR33610ADDAR?qs=Cb2nCFKsA8qZzeebnoCDFA%3D%3D) |
| M: Q1–Q9<br>F: Q12, Q13 | OE/nRESET drivers (Q1–Q6), 1-Wire shifters (Q7–Q9), sensor-bus isolation (Q12, Q13) | BSS138BK,215 | SOT-23 | 15 | $0.115 | $1.73 | [Mouser](https://www.mouser.com/en/ProductDetail/Nexperia/BSS138BK215?qs=A1cBxND5mHIu7uZeHkM5Xw%3D%3D) |
| M: Q10 | Surge-stopper FET (M1) | FDB3632 | D²PAK (TO-263) | 1 | $4.92 | $4.92 | [Mouser](https://www.mouser.com/ProductDetail/ON-Semiconductor-Fairchild/FDB3632?qs=FOlmdCx%2BAA01N97Our1LAA%3D%3D) |
| M: Q11 | Reverse-blocking FET (M2) | FDMS86101 (8 mΩ max @ 10 V gate) | Power56 (5 × 6 mm) | 1 | $2.99 | $2.99 | [Mouser](https://www.mouser.com/c/?q=FDMS86101) |
| F: Q14, Q15 | LED channel switches CH1, CH2 | DMN4035LQ-7 | SOT-23 | 6 | $1.00 | $6.00 | [Mouser](https://www.mouser.com/ProductDetail/Diodes-Incorporated/DMN4035LQ-7?qs=EBDBlbfErPxRap3SjDUtkA%3D%3D) |
| M: Q18–Q20 | Valve switches V1–V3 (3.3 V gate drive) | SI2356DS-T1-GE3 (40 V, 70 mΩ @ 2.5 V) | SOT-23 | 3 | $0.69 | $2.07 | [Mouser](https://www.mouser.com/c/?q=SI2356DS-T1-GE3) |
| M: Q21 | Pump switch | FDMS86500L | Power56 (5 × 6 mm) | 1 | $4.19 | $4.19 | [Mouser](https://www.mouser.com/en/ProductDetail/onsemi/FDMS86500L?qs=unG0t268Z%2FHjzOt5KnlSWw%3D%3D) |
| M: R70 | Input current shunt (U8 + U11) | WSK25125L000FEA (5 mΩ, 1 %, 1 W, 4-terminal) | 2512, Kelvin | 1 | $2.99 | $2.99 | [Mouser](https://www.mouser.com/c/?q=WSK25125L000FEA) |
| M: R5, R6 | USB D+/D− links | RC0603JR-070RL (0 Ω) | 0603 | 2 | $0.10 | $0.20 | [Mouser](https://www.mouser.com/c/?q=RC0603JR-070RL) |
| M: R17, R67, R91, R92 | M1 gate series, U2 supply filter, U11 input filter | RC0603FR-0710RL (10 Ω) | 0603 | 4 | $0.12 | $0.48 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-0710RL) |
| F: R111, R112 | LED gate resistors | RC0603FR-0733RL (33 Ω) | 0603 | 6 | $0.12 | $0.72 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-0733RL) |
| M: R22 | Debug-LED data series | RC0603FR-0747RL (47 Ω) | 0603 | 1 | $0.12 | $0.12 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-0747RL) |
| M: R13, R14, R81, R119–R121 | Load-cell filter, valve gate series, U8 gate RC | RC0603FR-07100RL (100 Ω) | 0603 | 6 | $0.12 | $0.72 | [Mouser](https://www.mouser.com/ProductDetail/YAGEO/RC0603FR-07100RL?qs=sGAEpiMZZMtNwx8wKGcP0iiifGQW6WGa) |
| M: R25 | Pump gate series | RC0603FR-07220RL (220 Ω) | 0603 | 1 | $0.12 | $0.12 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-07220RL) |
| M: R43 | Valve current-monitor divider | RC0603FR-07820RL (820 Ω) | 0603 | 1 | $0.12 | $0.12 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-07820RL) |
| M: R26, R32, R35–R39, R54, R63, R133<br>F: R103 | ADC/input series, 1-Wire pull-ups (5 V), U8 supply feed | RC0603FR-071KL (1 kΩ) | 0603 | 13 | $0.017 | $0.22 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-071KL) |
| M: R140–R145 | OE/nRESET drain resistors (survive a cable short to 24 V) | RC2010FK-071KL (1 kΩ, 0.75 W) | 2010 | 6 | $0.13 | $0.78 | [Mouser](https://www.mouser.com/c/?q=RC2010FK-071KL) |
| M: R41 | Valve current-monitor divider | RC0603FR-071K2L (1.2 kΩ) | 0603 | 1 | $0.12 | $0.12 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-071K2L) |
| M: R52, R53, R64, R65, R76, R77<br>F: R104, R106 | Floor-cable I²C pull-ups to 5 V | RC0603FR-072K2L (2.2 kΩ) | 0603 | 12 | $0.017 | $0.20 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-072K2L) |
| M: R4, R9, R40, R42, R51, R84, R85<br>F: R109, R110 | I²C pull-ups, float pull-up, U4 enable / diagnostics | RC0603FR-074K7L (4.7 kΩ) | 0603 | 13 | $0.017 | $0.22 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-074K7L) |
| M: R45 | U4 current-limit set | RC0603FR-074K87L (4.87 kΩ) | 0603 | 1 | $0.10 | $0.10 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-074K87L) |
| M: R74 | U8 output-clamp divider (≈ 30 V) | RC0603FR-074K99L (4.99 kΩ) | 0603 | 1 | $0.12 | $0.12 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-074K99L) |
| M: R15, R23 | USB-C CC pull-downs | RC0603FR-075K1L (5.1 kΩ) | 0603 | 2 | $0.12 | $0.24 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-075K1L) |
| M: R34 | VIN sense divider | RC0603FR-075K6L (5.6 kΩ) | 0603 | 1 | $0.12 | $0.12 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-075K6L) |
| M: R60 | U8 UV/OV divider | RC0603FR-076K04L (6.04 kΩ) | 0603 | 1 | $0.12 | $0.12 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-076K04L) |
| M: R28 | Valve-rail sense divider | RC0603FR-078K2L (8.2 kΩ) | 0603 | 1 | $0.12 | $0.12 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-078K2L) |
| M: R3, R16, R21, R24, R29–R31, R61, R80, R82, R88–R90, R95, R96, R131, R134–R139<br>F: R99, R105, R125, R126 | Pull-ups, pull-downs, gate series | RC0603FR-0710KL (10 kΩ) | 0603 | 34 | $0.017 | $0.58 | [Mouser](https://www.mouser.com/ProductDetail/YAGEO/RC0603FR-0710KL?qs=grNVn54RoB%2B3GtjbJj3wJQ%3D%3D) |
| M: R48 | Valve-rail bleed (24 V) | ERJ-PA3F1002V (10 kΩ, 1/3 W) | 0603 | 1 | $0.15 | $0.15 | [Mouser](https://www.mouser.com/c/?q=ERJ-PA3F1002V) |
| M: R46, R47, R55, R56, R68, R69 | Mux channel pull-ups, floors 1–3 | RC0603FR-0722KL (22 kΩ) | 0603 | 6 | $0.12 | $0.72 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-0722KL) |
| M: R79 | 5 V buck feedback | RC0603FR-0724K9L (24.9 kΩ) | 0603 | 1 | $0.12 | $0.12 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-0724K9L) |
| M: R94 | 3.3 V buck feedback | RC0603FR-0743K2L (43.2 kΩ) | 0603 | 1 | $0.12 | $0.12 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-0743K2L) |
| F: R96 | nRESET pull-up / sensor-rail enable | RC0603FR-0747KL (47 kΩ) | 0603 | 3 | $0.12 | $0.36 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-0747KL) |
| M: R10–R12, R18–R20, R27, R33, R44, R66, R75, R78, R83, R93, R97, R122–R124, R132<br>F: R101, R113, R114, R127–R130 | Gate pull-downs, divider and feedback tops, enables | RC0603FR-07100KL (100 kΩ) | 0603 | 40 | $0.017 | $0.68 | [Mouser](https://www.mouser.com/ProductDetail/YAGEO/RC0603FR-07100KL?qs=e1ok2LiJcmaihem8Va5%2Fsw%3D%3D) |
| M: R73 | U8 output-clamp divider (≈ 30 V) | RC0603FR-07115KL (115 kΩ) | 0603 | 1 | $0.12 | $0.12 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-07115KL) |
| M: R59 | U8 UV/OV divider | RC0603FR-07243KL (243 kΩ) | 0603 | 1 | $0.12 | $0.12 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-07243KL) |
| M: R62 | U8 shutdown pull-up | RC0603FR-071ML (1 MΩ) | 0603 | 1 | $0.12 | $0.12 | [Mouser](https://www.mouser.com/c/?q=RC0603FR-071ML) |
| M: SW1, SW2 | Reset / boot buttons | E-Switch TL3342F160QG | 5.2 × 5.2 mm SMD | 2 | $0.59 | $1.18 | [Mouser](https://www.mouser.com/c/?q=TL3342F160QG) |
| Off-board: ANT1 | 2.4 GHz antenna for U6 (U.FL) | Molex 146153-0100 (flex, U.FL, 100 mm) | Adhesive flex | 1 | $2.59 | $2.59 | [Mouser](https://www.mouser.com/c/?q=146153-0100) |
| Off-board: PSU1 | 24 V power adapter (plugs into J5) | MEAN WELL GST220A24-R7B (24 V, 9.2 A, 221 W) | Desktop, 4-pin DIN | 1 | $72.40 | $72.40 | [Mouser](https://www.mouser.com/c/?q=GST220A24-R7B) |
| Off-board: PSU1 cord | AC cord for PSU1 (IEC C14 inlet) | Qualtek 364018-01 (Schuko to C13, 1.8 m) | Power cord | 1 | $8.76 | $8.76 | [Digi-Key](https://www.digikey.com/en/products/detail/qualtek/364018-01/7360986) |
| Off-board: P1 | Submersible pump (plugs into J2) | SAILFLO 800 L/h, 5 m head, 24 V brushless | Submersible | 1 | $12.53 | $12.53 | [AliExpress](https://www.aliexpress.com/item/32820471213.html) |
| Off-board: V1-V3 | Floor valves (plug into J8-J10) | Direct-acting NC solenoid valve, 24 V DC, 6.5 W | 1/4" thread | 3 | $8.84 | $26.52 | [AliExpress](https://www.aliexpress.com/item/1005001385832132.html) |
| Off-board: S10 | Load cell, tank mass (plugs into J11) | CZL-601 single-point load cell, 40 kg | Aluminium bar | 1 | $9.68 | $9.68 | [AliExpress](https://www.aliexpress.com/item/32832590009.html) |
| Off-board: S11 | Float switch in the pump sump (plugs into J13) | Littelfuse 59630-1-T-02-A float switch | Panel mount | 1 | $9.68 | $9.68 | [Mouser](https://www.mouser.com/c/?q=59630-1-T-02-A) |
| Off-board: E1-E4 | Leak (E1, J12) and tray (E2-E4, J7) electrode pins | M3 304 stainless screw + nut set (2 per electrode) | Screw kit | 1 | $6.22 | $6.22 | [AliExpress](https://www.aliexpress.com/item/4000148857984.html) |
| Off-board: E1-E4 R | End-of-line resistor at each electrode | YAGEO MFR-25FBF52-1M (1 MΩ) | Axial THT | 4 | $0.10 | $0.40 | [Mouser](https://www.mouser.com/c/?q=MFR-25FBF52-1M) |
| Off-board: LP1-LP3 W | Light plates: white LED strip (CH1) | FSLHE-24V-2835X144W10 white strip, 4000K, 5 m reel | 10 mm strip | 2 | $34.98 | $69.96 | [SuperLightingLED](https://www.superlightingled.com/24v-2835-white-high-output-led-strip-lights-high-brightness-511lm-ft-p-6396.html) |
| Off-board: LP1-LP3 R | Light plates: deep red LED strip (CH2) | FSLSR-120-2835-660NM red strip, 660 nm, 5 m reel | 8 mm strip | 1 | $23.98 | $23.98 | [SuperLightingLED](https://www.superlightingled.com/fine-pitch-8mm-660nm-deep-red-2835-600-leds-strip-lights-p-6663.html) |
| Off-board: LP1-LP3 profiles | Light plates: aluminium channel with 60° lens, 1 m | QSG-1506F aluminium channel, 60° lens, 1 m | 1 m channel | 18 | $7.99 | $143.82 | [SuperLightingLED](https://www.superlightingled.com/led-diffuser-aluminum-channel-with-60-lens-for-10mm-led-strip-light-p-4687.html) |
| Off-board: W1 housings | Floor cable housings (both ends of 3 cables) | Molex 43025-1200 (Micro-Fit 3.0, 2×6) | Crimp housing | 6 | $0.81 | $4.86 | [Mouser](https://www.mouser.com/c/?q=43025-1200) |
| Off-board: W3 housings | Light-plate cable housing | Molex 43645-0500 (Micro-Fit 3.0, 1×5) | Crimp housing | 3 | $0.46 | $1.38 | [Mouser](https://www.mouser.com/c/?q=43645-0500) |
| Off-board: P1 housing | Pump cable housing | Molex 43645-0400 (Micro-Fit 3.0, 1×4) | Crimp housing | 1 | $0.43 | $0.43 | [Mouser](https://www.mouser.com/c/?q=43645-0400) |
| Off-board: Micro-Fit crimps | Crimp terminals for every Micro-Fit housing | Molex 43030-0007 crimp (20–24 AWG) | Crimp terminal | 100 | $0.136 | $13.60 | [Mouser](https://www.mouser.com/c/?q=43030-0007) |
| Off-board: V1-V3 housings | Valve cable housings | Amphenol G88MPH0222CEU (Micro Power Plus, 2-pos) | Crimp housing | 3 | $0.18 | $0.54 | [Mouser](https://www.mouser.com/c/?q=G88MPH02) |
| Off-board: V1-V3 crimps | Valve cable crimp terminals | Amphenol G88MPC0232CEU crimp (16–18 AWG) | Crimp terminal | 6 | $0.13 | $0.78 | [Mouser](https://www.mouser.com/c/?q=G88MPC0232CEU) |
| Off-board: S10 housing | Load-cell cable housing | JST PHR-5 | Crimp housing | 1 | $0.11 | $0.11 | [Mouser](https://www.mouser.com/c/?q=PHR-5) |
| Off-board: S11/E housings | Float and electrode cable housings | JST PHR-2 | Crimp housing | 5 | $0.10 | $0.50 | [Mouser](https://www.mouser.com/c/?q=PHR-2) |
| Off-board: PH crimps | Crimp terminals for the PH housings | JST SPH-002T-P0.5S crimp (24–30 AWG) | Crimp terminal | 25 | $0.035 | $0.88 | [Mouser](https://www.mouser.com/c/?q=SPH-002T-P0.5S) |
| Off-board: wire | Hook-up wire for all cables (6 colours, red for 24 V) | SparkFun PRT-11375, 22 AWG stranded, 6 × 25 ft | Spool kit | 2 | $25.95 | $51.90 | [Digi-Key](https://www.digikey.com/en/products/detail/sparkfun-electronics/PRT-11375/5956252) |
| Off-board: M3 screws | PCB mounting screws (main board + 3 floor boards) | Essentra 50M030050K012, M3 × 12 mm, nylon | Screw | 16 | $0.12 | $1.92 | [Mouser](https://www.mouser.com/c/?q=50M030050K012) |
| Off-board: M3 nuts | PCB mounting nuts | Keystone 4688, M3 nut, nylon | Nut | 16 | $0.15 | $2.40 | [Mouser](https://www.mouser.com/c/?q=Keystone%204688) |
| PCB: Main board | Bare PCB, main board (4-layer) | JLCPCB, min. order 5 boards | Bare board | 5 | $7.00 | $35.00 | [JLCPCB](https://jlcpcb.com/) |
| PCB: Floor board | Bare PCB, floor board (3 used) | JLCPCB, min. order 5 boards | Bare board | 5 | $0.80 | $4.00 | [JLCPCB](https://jlcpcb.com/) |
| Shipping: PCBs | PCB shipping, from Germany (cheaper for us) | DHL Germany | | 1 | $23.00 | $23.00 | |
| 3D: Enclosure set | 3D-printed parts, every part included in the quote | 3dprintmk, PLA | 3D print | 1 | $114.00 | $114.00 | [3dprintmk](https://www.3dprintmk.com/calculator.html) |
| Water: pipe | Water pipe: risers, floor runs, standpipes and drop pipes | Toro EHD1335-050 Blue Stripe poly, 0.510" ID (16 mm), 500 ft roll | 500 ft roll | 1 | $82.00 | $82.00 | [Irrigation King](https://www.irrigationking.com/1-2-500-57-psi-toro-blue-striper-poly-hose-ehd1335-050.html) |
| Water: bulkheads | Bulkhead grommets: inlet and overflow through each box floor | Irrigation King RKGR0016 double-lip grommet, 12 mm ID, 21 mm OD | Rubber grommet | 6 | $0.18 | $1.08 | [Irrigation King](https://www.irrigationking.com/large-16mm-double-lip-grommet.html) |
| Water: couplers | Through-floor couplers (riser and overflow connection) | Irrigation King RKB1616 16 mm barb x barb coupler | Insert barb coupler | 6 | $0.21 | $1.26 | [Irrigation King](https://www.irrigationking.com/insert-barb-connector-for-16mm-hose.html) |
| Water: end cap | End cap on the top floor's exit port | Irrigation King RKF8-16 figure 8 end closure, 16 mm | End closure | 1 | $0.19 | $0.19 | [Irrigation King](https://www.irrigationking.com/figure-8-end-closure-for-hose.html) |
| Water: elbows | 90 deg elbows (pipe runs and risers) | Irrigation King RKB1616L 16 mm barb elbow, 90° | Insert barb elbow | 9 | $0.16 | $1.44 | [Irrigation King](https://www.irrigationking.com/insert-barb-connector-elbow-for-16mm-hose.html) |
| Water: tees | Tee in each floor run, feeds the sponge filter | Irrigation King RKB1616T 16 mm barb tee | Insert barb tee | 3 | $0.27 | $0.81 | [Irrigation King](https://www.irrigationking.com/insert-barb-connector-tee-for-16mm-hose.html) |
| Water: tee reducers | Reduces each tee branch to 12 mm for the sponge filter | Irrigation King RKB1612 16 x 12 mm barb reducer | Insert barb reducer | 3 | $0.41 | $1.23 | [Irrigation King](https://www.irrigationking.com/insert-barb-reducer-16-mm-x-12-mm.html) |
| Water: sponge filters | Aquarium sponge filter on each tee (fresh water enters through it) | Aquarium Co-Op Pre Filter Sponge (Mini), 12.7 mm hole, Ø38 mm, trimmed to ~40 mm | Foam sponge | 3 | $1.99 | $5.97 | [Aquarium Co-Op](https://www.aquariumcoop.com/products/pre-filter-sponge) |
| **Total** |  |  |  |  |  | **$1066.38** | Shipping and import VAT excluded |


*Notice: These shipping costs are for a Balkan country so if youa re from EU or USA there are very high chances of having lower shipping costs*

*Notice: This is the highest possible ammount of LEDs that it can accomodate, you dont have to buy all of them*

*Notice: These are just recommendations that i have found to be secure and hopefully the cheapest possible option available. Do your onw research if you think that better deals exist on the current market depending on when you are buing it*.
---

# Features 

- **High Efficiency** - Greater production compared to normal gardening
- **Water Saving** - Lower consumption through optimised watering systems
- **Small occupation of space** - The vertical trait makes it suitable for homes
- **Care-Free operation** - Sensors and automation handle day to day care
- **User friendly** - No need of gardening expertise to start

---

# PCB Design

The PCB was designed specifically for this project and its layout.

Key concepts of the design:
- 4 layer on main PCB
- Work is split on two PCBs
- GND Plane on L2 for return path
- GND Fill on L1,L3,L4 for signal integrity
- Power Fills for certain areas of L3
- Protection circuits and components for safety

## PCB Layout

### Main PCB

_*Some pictures may have been distorted in order to fit them in the README.*

<img src="./Documentation/Pictures/Journal_AJ/Image62.png" width="80%" height="80%">

### Floor PCB

<img src="./Documentation/Pictures/Floor_PCB.png" width="100%" height="100%">

---
 
## Schematic

***Refer to the PDF file for better overview*** [PDF](Documentation/GrowHub_Elec.pdf)

### Main Schematic

#### Main Floor Schematic

<img src="./Documentation/Pictures/Main_Sch.png">

#### Board IO Schematic

<img src="./Documentation/Pictures/Board_IO_Sch.png">

### Floor Schematic

<img src="./Documentation/Pictures/Floor_Sch.png">

## Components Placement

<div align="center">

### Main PCB

<img src="./Documentation/Pictures/Main_PCB.png">

### Floor PCB

<img src="./Documentation/Pictures/Journal_AJ/Image68.png">

</div>

---

# Assembly Guide

## Hardware

***A visual representation of the whole project has been provided within repository files***

```
Hardware/FULLY_ASSEMBLED_PROJECT.step
```

It holds the hub (reservoir, pump, main board), all 3 floors (planter box, grid, lights lid, floor board) and the whole water system. The editable FreeCAD file is `Hardware/CAD_designs/growhub_design_v4.1_assembled.FCStd`.

<img src="Documentation/Pictures/growhub_assembled.png" width="420" alt="GrowHub fully assembled, 3 floors">

### 1. Order the PCBs and 3D Model

Navigate to: (For PCBs)

```bash
Hardware/KiCad/Gerbers/
```

Some files are in zip files due to github memory restrictions.

*Upload the G-Code files to your preferred manufacturer and order the parts.*

### 2. Order the Components

Whether you want to order it trough PCBA or solder it manually you should refer to the BOM file.

```bash
BOM.csv
```

I recommend getting PCBA or sorting them out before you start assembling because this is a big project with loads of components.

### 3. Soldering Process

I highly suggest using oven reflow or hot pad soldering for the SMD whether you have decided to assemble it yourself.

Solder in regions if you use a smaller heating plate and always double check how you place the components.

Place larger modules first and then every passive peripheral components.

Some soldering might require a soldering iron due to L1 fill and heat dissipation in the copper.

Recommended tools are:
- FLux
- Reflow soldering oven or Heating plate for soldering
- Tweezers for placing the components
- Solder paste
- Helping hands with a magnifying glass would be wonderfull

### 4. Assemble the PCBs in the Enclosure

***Materials needed for assembling:***

- 16x m3 Screw nuts (if you install main board +3 floor boards)
- Other screws should come with the designated components.

***Steps for assembling***

On the part with the PCB assembling you really just need to screw them in place and thats it. 4 m3 screw nuts and a good place for the external antenna.

How to assemble the 3D model:

The 3D prints arrive ready for stacking. There is no manual work needed and the latches for the PCBs are easy to mount on. The floors stack on top of each other safely so that they dont fall off so easily.

Stack order from the bottom: hub (reservoir), then for each floor a planter box with its grid, then a lights lid. The next floor's planter box sits on the lid of the floor below, so each floor adds 400 mm and the 3-floor tower is about 1.49 m tall. **Turn every other floor 180°** (floor 2 faces the other way): that is what lines up the water pipes below.

### 5. Water System: Pump, Pipes and Mounting

<img src="Documentation/Pictures/growhub_water_system.png" width="420" alt="GrowHub water system: pump, risers, distribution pipes, filters and overflows">

One pump in the reservoir feeds every floor. The water goes up, zig-zags through each floor and falls back down through the overflows ([route sketch](Documentation/growhub_water_route_v1.svg)).

***How the water flows***

1. **Pump.** A 24 V submersible pump sits on the reservoir floor on its suction feet, in the back-left corner, under floor 1's inlet. It pushes water up a 16 mm riser.
2. **Into a floor.** A rubber bulkhead grommet sits in the Ø21 hole in the box floor, and a 16 mm barbed coupler is pushed through it. The riser pushes onto the coupler's lower barb and the floor pipe onto its upper barb. The grommet's double lip seals both sides of the floor, so the box stays watertight.
3. **Across the floor.** Inside the box a 16 mm pipe runs along the back wall, just under the grid. A tee in the middle, reduced to 12 mm on its branch, feeds an aquarium sponge filter that hangs in the water, so the fresh water enters through the filter.
4. **Up to the next floor.** At the opposite corner the pipe turns up into the exit port. A riser goes through the lights lid frame into the next floor's coupler. Because every other floor is turned 180°, the same printed box works on every level and the water zig-zags left and right like in the sketch.
5. **Top floor.** Its exit port is closed with a figure 8 end closure. A 4th floor would connect there.
6. **Overflow.** A standpipe in the front corner keeps the water 45 mm deep, which covers the bottom 30 mm of the net cups. Extra water runs down the standpipe into a drop pipe, falls into the floor below, and from floor 1 back into the reservoir.

***Fitting positions*** (mm from the centre of the planter box, floor 1 orientation; x along the long side)

| Fitting | Where | Hole |
|---|---|---|
| Inlet bulkhead + coupler | x −290, y +160, through the box floor | Ø21 in the planter box |
| Exit port / riser to the next floor | x +290, y −160 | Ø36 in the lights lid frame |
| Overflow standpipe | x +230, y −167, top 45 mm above the box floor | Ø21 in the planter box, Ø31 in the lid of the floor below |
| Sponge filter | x 0, y +160, hanging from the tee | none |

The holes are in the updated prints: `Hardware/CAD_designs/growhub_design_v4.1-planter_box_v1.2.step` and `Hardware/CAD_designs/growhub_design_v4.1-lights_v1.1.step`. Print these instead of planter_box_v1.1 and the old lights lid.

***Water system parts (3 floors)***

| Part | Spec | Qty |
|---|---|---:|
| Submersible pump | 24 V DC, brushless, at least 2.5 m head, 16 mm (½") outlet, under 3 A (fuse F1 is 3 A) | 1 |
| Pipe | 16 mm PE poly tubing, 0.510" ID | ~4.5 m |
| Bulkhead grommet | 16 mm double lip, 12 mm ID, 21 mm OD (fits the Ø21 holes) | 6 |
| Coupler (through the grommet) | 16 mm barb × barb | 6 |
| End cap | 16 mm figure 8 end closure | 1 |
| Elbow | 16 mm barb, 90° | 9 |
| Tee + reducer | 16 mm barb tee, branch reduced to 12 mm barb | 3 + 3 |
| Aquarium sponge filter | Ø38 mm, 12.7 mm hole, trimmed to ~40 mm long, push-on | 3 |
| Suction feet | usually included with the pump | 4 |

***Wiring***

- **Pump:** plugs into **J2** on the main board (Molex Micro-Fit, 4 pin). The board switches it with Q21 and protects it with the 3 A fuse F1. Run the cable along the reservoir floor to the main board compartment and keep it away from the pump intake.
- **Floors:** each floor board connects to the main board with one floor cable: **J4 / J14 / J15** on the main board to **J6** on the floor board. Run the cables up the back of the tower along a lights lid post. Floor 2 is turned 180°, so its board sits in the opposite corner and its cable crosses over at that level.
- **Light plates:** each lights lid plugs into **J3** on its floor board.
- **Power:** the 24 V adapter plugs into **J5** on the main board.

---

# Software

Everything lives under `Software/website`. Compose brings up **backend**, **AI**, **nginx frontend**, and an optional **simulator**.

### Stack

| Piece | Location | Notes |
|---|---|---|
| Frontend | `frontend/` | Static HTML/CSS/JS (landing, how-it-works, shop, demo, login, dashboard) |
| Nginx | `nginx.conf` | Serves the site on `:5000` and proxies `/api/` → backend (same-origin cookies) |
| Backend | `backend/` | FastAPI on `:8000` — auth, web dashboard APIs, device ingest, AI status/controls |
| AI | `ai/` | FastAPI on `:8001` — chat + reviews; talks to the backend with `GROWHUB_AI_KEY` |
| Database | SQLite | Accounts, sessions, hub history / plants / camera source / AI summaries |
| Simulator | `backend/esp32_simulator.py` | Fake hub telemetry + optional OpenCV webcam frames |

### Product surfaces

- **Landing** (`index.html`) — product story and contact
- **How it works** — AI care explainer + path into the demo
- **Catalog** (`shop.html`) — Hub / planter tile / stack modules from `/api/web/tiles`
- **Live demo** (`demo.html`) — `POST /api/auth/demo` guest session, then dashboard
- **Login / verify** — email + password; verification via Resend or backend log when unset
- **Dashboard** — plant stats, history (1h / 24h / 7d), camera (webcam or stock images), AI chat, plant picker  
  Guest sessions can **view** the shared hub but cannot change plants, camera source, or actuators via AI

### What the backend tracks

- Hub + per-tile telemetry: water temp / heater, EC, pH, reservoir level, air temp, humidity, light, flow
- Offline detection from report cadence (missed reports → hub offline UI)
- Sustained alerts (pH out of range, low/no flow, low water, cold water) — noisy single readings do not fire
- Actuator modes for lights / pump / heater (`auto` | `on` | `off`), returned to devices on the next telemetry cycle
- Camera frames in memory only (size-capped uploads); optional stock image folder for demos without a webcam
- Shared SQLite history (averaged charts, ~7 day retention)

### How to run (Docker, recommended)

From `Software/website`:

```bash
cp .env.example .env   # optional; fill LLM / email / secrets for a fuller setup
docker compose up -d --build
```

| URL | What |
|---|---|
| http://localhost:5000/ | Marketing site |
| http://localhost:5000/demo.html | Guest demo entry |
| http://localhost:5000/dashboard.html | Dashboard (login or demo) |
| http://localhost:8000/ | Backend API (direct; prefer `:5000/api/` from the browser) |
| http://localhost:8001/ | AI service |

```bash
docker compose down        # keep SQLite volume
docker compose down -v     # wipe growhub-data
```

The simulator mounts `/dev/video0`. Remove the `devices:` block in `compose.yaml` if you have no camera.

### How to run (manual)

1. Backend: from `Software/website/backend`, `uvicorn main:app --reload --port 8000`
2. Frontend: either nginx with `nginx.conf`, or temporarily `python -m http.server 5000` from `frontend/` (API calls should still hit the same origin or set `GROWHUB_API_ORIGIN`)
3. AI (optional): from `Software/website/ai`, run its uvicorn entry on `8001` with `GROWHUB_API_BASE` and keys set
4. Simulator: `python esp32_simulator.py` (needs `GROWHUB_DEVICE_KEY` matching the backend)

### Environment (high level)

Copy `Software/website/.env.example` → `.env`. Important knobs:

| Variable | Purpose |
|---|---|
| `GROWHUB_DEVICE_KEY` | Required for device ingest (unset → rejected unless `GROWHUB_ALLOW_INSECURE_DEVICE=1`) |
| `GROWHUB_AI_KEY` | Shared secret for AI ↔ backend status/controls and AI-key dashboard reads |
| `GROWHUB_TRUST_PROXY` | `1` in compose so rate limits use nginx `X-Real-IP` / `X-Forwarded-For` |
| `GROWHUB_COOKIE_SECURE` | `1` when serving HTTPS |
| `GROWHUB_WEB_ORIGIN_REGEX` | Allowed browser origins for cookies/CORS (default: localhost + LAN) |
| `LLM_API_KEY` / `LLM_BASE_URL` / `LLM_MODEL` | OpenAI-compatible provider for chat + reviews |
| `RESEND_API_KEY` / `GROWHUB_EMAIL_FROM` | Verification + contact email (empty → log verification links) |
| `GROWHUB_PUBLIC_URL` | Absolute base for verification links in production |

### Useful API routes

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/auth/register` · `/login` · `/demo` · `/logout` | Accounts + guest demo |
| GET | `/api/auth/me` | Current user (`email`, `is_demo`) |
| GET | `/api/web/plant-stats` | Dashboard snapshot (auth or AI key) |
| GET | `/api/web/history?device=…&range=1h` | Chart history |
| PUT | `/api/web/plants` · `/camera-source` | Hub config (**non-demo users only**) |
| GET | `/api/web/camera` · `/camera/stream` | Still / MJPEG |
| POST | `/api/web/contact` | Contact form (honeypot + rate limit) |
| POST | `/api/device/telemetry` · `/camera` | Device ingest (`X-Device-Key`) |
| GET/PUT | `/api/ai/controls` | Actuator modes (`X-AI-Key`) |
| POST | AI `:8001/chat` · `/review` | Logged-in chat / on-demand review |

### Tests

From `Software/website/backend` (with `requirements-dev.txt` installed):

```bash
python -m pytest tests/ -q
```

Covers demo/auth, web API, security guards (demo read-only, device fail-closed, upload cap, proxy IP), and static frontend/nginx contracts.

### Deploy notes

For anything beyond local compose: use strong secrets (not the `dev-*-key` defaults), set `GROWHUB_COOKIE_SECURE=1` on HTTPS, prefer exposing only `:5000` (or your TLS terminator) rather than publishing `:8000` / `:8001`, and keep `GROWHUB_TRUST_PROXY` aligned with whether a reverse proxy sits in front of the backend.

---

# Firmware

ESP-IDF firmware for the Hub MCU lives under **Firmware/firmware**. Target is the **ESP32-S3-WROOM-1U-N16R8** (16 MB flash, 8 MB octal
PSRAM) matching the main board.

### Status

Scaffolding is in place; this is **not** a finished production image yet. `app_main` currently logs a start line. Actuator control,
safe-state latching, and a USB bench console are implemented to bring up and exercise the nine FW-27 actuator pins on real hardware
or a DevKit.

### Layout

| Path | Role |
|---|---|
| `main/main.c` | ESP-IDF entry (`app_main`) |
| `main/board.h` + `Kconfig.projbuild` | Pin map + board variant (`GROWHUB_REV_A` or `BENCH_DEVKITC1`) |
| `main/actuators*.{c,h}` | Valve / pump / dose-select / OE / nRESET API, latching faults, pin reports |
| `main/safe_state.c` | Drive actuator pins low and latch untill reboot |
| `main/bench_cosnole.c` | USB console commands for pin dump, valve open/close, safe, restart |
| `main/hw_if/` + `hw_*_esp.c` | Thin hardware interface (pins, time, lock, system) |
| `sdkconfig.defaults` | ESP32-S3 + 16 MB flash + octal PSRAM defaults |
| `sdkconfig.bench` | Extra config overlay for DevKit bench work |
| `partitions.csv` | Partition table |

### Build (ESP-IDF)

Needs a normal ESP-IDF environment with `IDF_PATH` set (ESP-IDF v5.x recommended).

```bash
cd Firmware/firmware
idf.py set-target esp32s3
# Pick a board variant in menuconfig - GrowHub board
idf.py menuconfig
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor  # adjust port as needed
```

For bench bring-up on a DevKit, use the `BENCH_DEVKITC1` Kconfig choice (and `sdkconfig.bench` where helpful). On the real Hub PCB, use
`GROWHUB_REV_A`.

### What works today vs next

**In tree now**

- Actuator boot latch + init / safe-state
- Valve open/close and pump on/off with refusal reasons (busy, another valve, pin fault, ...)
- Bench console over USB for manual pin checks

**Still to do**

- Sensors, floor bus, networking, and posting telemetry/camera to `/api/device*`
- Applying dashboard/AI control modes (`lights` / `pump` / `heater`) from the backend response

Untill the device firmware talks to the cloud API, use the **website simulator** (`esp32_simulator.py` in Compose) to drive the dashboard.

---

# Current Status

- [X] Initial Concept
- [X] Component List
- [X] Schematic Layout Main PCB
- [X] PCB Design Main PCB
- [X] Schematic Layout Floor PCB
- [X] PCB Design Floor PCB
- [X] Firmware (ESP-IDF scaffolding + actuators / bench console; sensors & cloud link still open)
- [X] Software (website, guset demo, AI, tests, docker)
- [X] Final BOM
- [X] Create a Zine (if needed)
- [X] Functional build
- [ ] Add more sensors
- [ ] Lower BOM costs
- [ ] v2.0 Build

---

# Creators

### Ajakovski - Hardware and PCB Design

### soggy8 - 3D Design and Software

# License

This project is licensed under the **MIT License** - see [LICENSE](LICENSE) for full terms.

