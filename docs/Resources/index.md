---
title: Resources
---

# Resources

Download the firmware and mechanical design files for my **Joint 1 Servo Subsystem**, developed for Team 102’s Modular Spider Leg project in RAS 304.

## Firmware

The MPLAB X project contains the firmware and MCC configuration for the PIC18F57Q43. The firmware receives joint-angle commands over UART, controls the Hitec HS-485HB servo through PWM, and uses SW1 and the blue LED for the manual 90° test.

[Download the MPLAB X project](SpiderLeg_Akshan.X.zip)

Extract the ZIP and open the `SpiderLeg_Akshan.X` project folder in MPLAB X.

## Mechanical CAD

The CAD archive contains the design files for the custom mechanical parts used in the servo subsystem.

[Download the subsystem CAD files](SpiderLeg_Subsystem_CAD.zip)

## Related Documentation

- [Block Diagram](../01-Block-Diagram/Block-Diagram.md) — Subsystem architecture, signal flow, and power rails.
- [Component Selection](../02-Component-Selection/Component-Selection.md) — Component choices and PIC pin assignments.
- [Bill of Materials](../03-BOM/BOM.md) — Parts, quantities, sources, and costs.
- [Schematic](../04-Schematic/schematic.md) — Circuit diagram and KiCad project files.
- [PCB Design](../05-PCB-Design/PCB-Design.md) — Board layout and photos of the bare and assembled PCB.
- [Power Budget](../05-Power-Budget/Power-Budget.md) — Estimated loads on the logic and servo rails and the available current from the 9 V supply.
