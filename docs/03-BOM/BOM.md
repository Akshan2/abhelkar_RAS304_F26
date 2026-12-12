# Bill of Materials

## Overview

This bill of materials includes all components required for the servo and OLED control subsystem. Components available from the TECH162 inventory are listed because they are part of the design, but they have a **$0 purchase cost**. The PIC18F57Q43 Curiosity Nano is already owned and also has a $0 additional cost.

The quantities in the **Order Qty.** column include spare components where appropriate. The OLED and servo are reusable off board modules, so only one of each is requested. Prices are in US dollars.

## Purchase Summary

| Vendor | Items to Purchase | Subtotal |
| --- | --- | ---: |
| Amazon | Hosyond 2.42-inch OLED and Comimark 10-piece B10K potentiometer pack | $22.88 |
| Hitec | HS-485HB servo | $28.99 |
| DigiKey | Three push buttons | $0.57 |
| **Total Before Shipping and Tax** |  | **$52.44** |

## Major Components

| Component | Reference | Required Qty. | Order Qty. | Unit Cost | Order Total | Manufacturer | Part Number | Source / Status |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- | --- |
| PIC18F57Q43 Curiosity Nano | U1 | 1 | 0 | $0.00 | $0.00 | Microchip | DM164150 | Already owned |
| 2.42-inch 128×64 I²C OLED, SSD1309 | J3 | 1 | 1 | $15.59 | $15.59 | Hosyond | ASIN B0G2RFLG1L | [Amazon](https://a.co/d/0i3j9NDr) |
| HS-485HB analog servo | J2 | 1 | 1 | $28.99 | $28.99 | Hitec | 33485S | [Hitec](https://www.hiteccs.com/actuators/product-details/HS-485HB) |
| 5 V, 1.5 A linear regulator, TO-220 | U2, U3 | 2 | 0 | $0.00 | $0.00 | Taejin | LM7805T | TECH162 stock |
| Regulated 9 V, 3 A power supply | Off-board | 1 | 0 | $0.00 | $0.00 | BestCH | 9V3A power supply | TECH162 stock |

## Power Protection, Connectors, and Debug Hardware

| Component | Reference | Required Qty. | Order Qty. | Unit Cost | Order Total | Manufacturer / Part Number | Source |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| PCB-mount barrel jack | J1 | 1 | 0 | $0.00 | $0.00 | Same Sky PJ-102AH | TECH162 stock |
| 2 A, 5×20 mm fuse | F1 | 1 | 0 | $0.00 | $0.00 | Eaton BK1-S500-2-R | TECH162 stock |
| 1.6 A, 5×20 mm fuse | F2 | 1 | 0 | $0.00 | $0.00 | Littelfuse 021701.6MXP | TECH162 stock |
| 0.5 A, 5×20 mm fuse | F4 | 1 | 0 | $0.00 | $0.00 | Schurter 0034.1513 | TECH162 stock |
| PCB fuse holder for 5×20 mm fuse | F1, F2, F4 | 3 | 0 | $0.00 | $0.00 | Keystone 4628 | TECH162 stock |
| 2×4 IDC ribbon-cable header and cable | J4 | 1 set | 0 | $0.00 | $0.00 | 2.54 mm IDC hardware | TECH162 stock |
| Breakaway 1×4 male header | J5 | 1 | 0 | $0.00 | $0.00 | 2.54 mm header strip | TECH162 stock |
| 1×2 jumper header and shunt | JP1 | 1 set | 0 | $0.00 | $0.00 | 2.54 mm header and shunt | TECH162 stock |
| Single-row female header strips soldered to the subsystem PCB | U1 connection | 2 strips | 0 | $0.00 | $0.00 | 2.54 mm female header strips | TECH162 stock |
| Matching single-row male header strips on the PIC | U1 connection | 2 strips | 0 | $0.00 | $0.00 | 2.54 mm male header strips | TECH162 stock |
| SPST-NO through-hole tactile switch | SW1 | 1 | 3 | $0.19 | $0.57 | GCT SWT0325-073016TSK | [DigiKey](https://www.digikey.com/en/products/detail/gct/SWT0325-073016TSK/28022330) |

## Passives and Indicators

| Component and Rating | Reference | Qty. | Purchase Cost | Source |
| --- | --- | ---: | ---: | --- |
| 0.33 µF, 50 V capacitor | C1, C5 | 2 | $0.00 | TECH162 capacitor assortment |
| 0.1 µF, 50 V capacitor | C2, C4, C6, C7 | 4 | $0.00 | TECH162 stock |
| 10 µF, 16 V non-electrolytic capacitor | C3 | 1 | $0.00 | TECH162 capacitor assortment |
| 1000 µF, 35 V electrolytic capacitor | C8 | 1 | $0.00 | Salvaged from an old monitor |
| 1 µF, 50 V capacitor | C9 | 1 | $0.00 | TECH162 capacitor assortment |
| 10 kΩ B10K linear rotary potentiometer | RA0 input | 1 used, 10-pack purchased | $7.29 per pack | [Amazon](https://www.amazon.com/dp/B07WWLC33K); purchased by a teammate; 9 spares |
| 220 Ω, 1/4 W resistor | R1 | 1 | $0.00 | TECH162 resistor kit |
| 330 Ω, 1/4 W resistor | R2, R4, R5 | 3 | $0.00 | TECH162 resistor kit |
| 10 kΩ, 1/4 W resistor | R3 | 1 | $0.00 | TECH162 resistor kit |
| Blue LED | D1 | 1 | $0.00 | TECH162 LED assortment |
| Red LED | D2 | 1 | $0.00 | TECH162 LED assortment |
| Yellow LED | D3 | 1 | $0.00 | TECH162 LED assortment |

## Cost Summary

The total cost of components that must be purchased is approximately **$52.44 before shipping and tax**.

The PIC board is already owned. The regulators, power supply, fuses, fuse holders, connectors, capacitors, resistors, LEDs, headers, ribbon cable hardware, and other general components are available from TECH162 stock or were salvaged and therefore add no purchase cost. A teammate purchased the 10-piece potentiometer pack for $7.29; one potentiometer is used in the subsystem.

The purchase costs included in this BOM are:

1. **Amazon**
    - One Hosyond 2.42-inch OLED: **$15.59**
    - One 10-piece Comimark B10K potentiometer pack: **$7.29**
    - Subtotal: **$22.88**

2. **Hitec**
    - One Hitec HS-485HB servo
    - Subtotal: **$28.99**

3. **DigiKey**
    - Three through-hole push buttons
    - Subtotal: **$0.57**
