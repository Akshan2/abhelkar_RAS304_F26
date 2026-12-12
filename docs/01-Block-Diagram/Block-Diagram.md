---
title: Individual Block Diagram
---

# Individual Block Diagram

## Subsystem Purpose

This subsystem controls the first rotational joint of the team's modular spider leg. It receives an angle from the main controller, positions the Hitec HS-485HB servo, and provides local controls and indicators for testing.

## Final System Architecture

The PIC18F57Q43 is the subsystem controller. It receives angle commands over UART1 RX on RF0 and generates a 50 Hz PWM signal on RC2 to control the servo. The servo's internal position control circuit moves it to the commanded position. The PIC does not read a separate sensor to measure the actual joint angle.

The subsystem also includes a 2.42-inch I²C OLED for local display, SW1 for a manual test, and blue LED D1 as a visual code controlable indicator. I²C SCL connects to RB1 and SDA connects to RB2. Pressing SW1 commands 90° while the button is held; D1 flashes briefly when the button press is detected.

An external 9 V supply feeds two LM7805 regulators. One regulated 5 V rail powers the PIC, OLED, and logic. The second 5 V rail powers the servo. The two rails share a common ground.

## Main Interfaces

| Block | Signal or connection | Purpose |
|---|---|---|
| Main controller to PIC | UART1 RX, RF0 | Receives the requested joint angle |
| PIC to servo | PWM1OUT1, RC2 | Sends the 50 Hz servo control signal |
| PIC to OLED | I²C: RB1 SCL, RB2 SDA | Connects the local display |
| SW1 to PIC | RF7 input | Starts the manual 90° test while pressed |
| PIC to D1 | RF4 output | Flashes the blue status LED briefly when SW1 is pressed |
| Power input | External 9 V supply | Feeds the subsystem regulators |
| Main logic rail | LM7805, regulated 5 V | Powers the PIC, OLED, and logic |
| Servo rail | Separate LM7805, regulated 5 V | Powers the HS-485HB servo |

RF1 is configured as UART1 TX, but the current time period and project scope the servo control code does not use it to send status data.

## Design Decisions

The HS-485HB servo was selected because its built in position control circuit lets the PIC command an angle using one PWM output. This avoids the need for a separate motor driver.

The servo has its own 5 V regulator because it can draw substantially more current than the PIC and display, especially under load. Separating the servo supply helps reduce the effect of servo current changes on the logic supply.

UART provides a connection between this subsystem and the main controller. The manual button and LED also make it easier to test the servo subsystem independently.

## Subsystem Block Diagram

![Block diagram of the Spider Leg servo subsystem](AKBH_BLOCK_DIAGRAM.png)

*Figure 1. Subsystem architecture showing the PIC, servo, OLED, communication signals, manual test input, status LED, and power rails.*
