---
title: Home
---

# Spider Leg Joint 1 Servo Subsystem

**Individual Project Datasheet · RAS 304 · Team 102 · Fall 2026**

## Project Summary

This subsystem controls the first rotational joint of our modular spider leg. A PIC18F57Q43 receives joint angle commands over UART and generates a 50 Hz PWM signal to position a Hitec HS-485HB servo. The subsystem also includes a 2.42-inch I²C OLED for local display, a push button for manual testing, and an LED for visual indication.

The PIC and display use the main 5 V supply. A separate 5 V rail powers the servo to help isolate its higher current demand from the controller and display.

## My Contribution

I designed the whole leg and integrated the servo subsystem, including its component selection, block diagram, schematic, PCB, bill of materials, and power budget. I also configured and programmed the PIC to receive UART angle commands, control the servo through PWM, and respond to the manual test button.

## Completed Subsystem

![Assembled Joint 1 servo subsystem with the servo and printed Base](pic-subsystem.jpeg)

*The completed Joint 1 servo subsystem for Team 102’s Modular Spider Leg.*

## Subsystem Overview

| Function | Component or PIC connection |
|---|---|
| Controller | PIC18F57Q43 |
| Servo control | Hitec HS-485HB; PWM output on RC2 |
| UART angle input | UART1 RX on RF0 |
| OLED communication | I²C: RB1 SCL and RB2 SDA |
| Manual test button | SW1 on RF7 |
| Status LED | D1 on RF4 |
| Power | External 9 V input and separate 5 V logic and servo rails |

## Project Pages

- [Block Diagram](01-Block-Diagram/Block-Diagram.md)
- [Component Selection](02-Component-Selection/Component-Selection.md)
- [Bill of Materials](03-BOM/BOM.md)
- [Schematic](04-Schematic/schematic.md)
- [PCB Design](05-PCB-Design/PCB-Design.md)
- [Power Budget](05-Power-Budget/Power-Budget.md)
