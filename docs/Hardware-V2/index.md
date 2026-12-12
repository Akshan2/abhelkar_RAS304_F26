---
title: Hardware V2.0
---

# Hardware V2.0

The next revision of the Joint 1 Servo Subsystem would replace the Hitec servo with a DYNAMIXEL smart actuator, redesign the actuator power supply, and make the PCB easier to troubleshoot. These changes address two limitations of the assembled board: the servo regulator has little current margin, and the PIC cannot read back the actuator’s position.

## 1. Replace the Servo with a DYNAMIXEL Actuator

The current Hitec HS-485HB receives a PWM angle command from the PIC18F57Q43. For V2.0, I would use a DYNAMIXEL actuator with built-in position feedback. The PIC would send a target position over a serial bus and read back the actuator’s output position over the same connection. The firmware could compare the target and reported positions and flag a persistent error. This gives the PIC position feedback without adding a separate sensor or using the RA0 potentiometer for that purpose.

I would select the actuator based on the joint’s required torque, speed, and range of motion. The selected model would determine the serial interface and any interface circuitry required on the PCB. I would also revise the mounting bracket and shaft coupling to fit the new actuator. During testing, I would compare the reported position with the leg’s actual angle at several points under load to check for play or flex in the linkage.

## 2. Redesign the Actuator Power Supply

The assembled PCB uses two LM7805 regulators to provide separate 5 V rails for the logic and servo. The servo rail’s estimated stall load, including its indicator LED, is **1,210 mA**. With a 25% design margin, the budget reaches **1,512.5 mA**, slightly above the **1,500 mA** nominal regulator rating used in the power budget. At the estimated stall load, dropping 9 V to 5 V would dissipate approximately **4.84 W** in the servo regulator. The assembled board has no separate heat sink.

For V2.0, I would size the actuator supply, wiring, and protection for the selected DYNAMIXEL model’s voltage and peak current requirements. I would recalculate the power budget before deciding whether to retain the current **9 V, 3 A** adapter. The PIC and OLED would stay on a separate 5 V logic rail, with the actuator’s high-current return routed away from sensitive logic paths. I would measure both rails during startup, direction changes, and repeated motion under load to check for voltage dips and excessive heating.

## 3. Make the PCB Easier to Troubleshoot

The fabricated board has labeled test pads with no test-point hardware installed. For V2.0, I would place accessible probe points for the input supply, logic rail, actuator supply, and actuator communication signals. I would add nearby ground points for oscilloscope measurements and print the power, ground, and data pin labels beside each connector.

If the joint stopped moving, these changes would let me check whether the actuator had power, whether a position command reached it, and whether it returned position data. That would help narrow the fault to the power supply, communication link, or mechanical assembly.

## Design References

- [Schematic](../04-Schematic/schematic.md)
- [PCB Design](../05-PCB-Design/PCB-Design.md)
- [Power Budget](../05-Power-Budget/Power-Budget.md)
