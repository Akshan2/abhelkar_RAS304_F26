# Driver PIC 1 (Servo + Display)

This page covers the components for **Driver PIC 1**: the joint-1 servo and the diagnostic display. Driver 1 receives target positions from the Main Processor PIC, drives the joint, shows leg status on the display, and reports status back.

**Selection criteria used for both components**

* Runs on 5V.
* Has a manufacturer or available datasheet.
* Uses few pins and easy to integrate.

  

---

**Hip Joint Servo (Rotary Actuator)**

1. Hitec HS-485HB standard analog servo

    ![](HS-485HB.jpg)

    * $28.99/each
    * [HS-485HB product page at Amzaon](https://a.co/d/0c83S3Ro)
    * [HS-485HB manufacturer datasheet](https://media.digikey.com/pdf/Data%20Sheets/Hi-Tech/HS-485HB.pdf)

    | Pros | Cons |
    | ---- | ---- |
    | Position control is built in: the internal potentiometer holds the commanded angle, so the PIC only outputs one 50 Hz PWM signal and no driver IC is needed. | Stall current is 1.0 A at 4.8 V and 1.2 A at 6 V per the datasheet, so the regulator and wiring must be sized for it, and the servo cannot be powered from the PIC's 5V pin. |
    | Stall torque of 4.8 kgf·cm at 4.8 V and 6.0 kgf·cm at 6 V in a 45 g package gives the highest torque per gram of the three options. | Karbonite (plastic) gears can strip under shock loads such as a leg strike, and metal-gear servos cost more. |
    | It runs from the same 4.8–6 V range as the logic, and the manufacturer datasheet lists stall current, idle current, speed, and dimensions, which makes the power budget straightforward. | The servo gives no position output, so the Nano cannot confirm that the joint reached the angle. The status sent to the Main Nano is the commanded value, not a measured one. |

2. NEMA 17 bipolar stepper (17HS15-1704S) with DRV8825 stepper driver carrier

    ![NEMA-17.png](NEMA-17.png)

    * Motor: $9.98
    * [17HS4023S Stepper motor product page at Amazon](https://a.co/d/0dAFWEmr)
    * [17HS15-1704S full datasheet](https://www.laskakit.cz/user/related_files/73231_1624__ps_1199sm-17hs4023-etc.pdf)

    ![](DRV8825.jpg)

    * Driver: $15.95
    * [DRV8825 driver product page at Pololu](https://www.pololu.com/product/2133)
    * [DRV8825 datasheet (Texas Instruments)](https://www.ti.com/lit/ds/symlink/drv8825.pdf)

    | Pros | Cons |
    | ---- | ---- |
    | The motor's rated current of about 0.7 A per phase is well under the DRV8825 carrier's roughly 1.5 A limit without a heat sink, so no extra cooling is needed. | Holding torque is only about 14 N·cm (roughly 1.4 kgf·cm), about a third of the HS-485HB's 4.8 kgf·cm at 4.8 V, so a gearbox would likely be needed for a hip joint, adding cost, backlash, and mass. |
    | The DRV8825 provides up to 1/32 microstepping from a 1.8° step motor, and the PIC only has to output STEP and DIR pulses with no PWM timing constraints. | The DRV8825 needs an 8.2–45 V motor supply (the motor is rated for 12 V), so it cannot run from the 5–6 V logic rail and adds a second power rail, regulator, and power budget line. |
    | The shaft holds position while the coils are energized with no gear train to strip, and the DRV8825 adds over current protection, thermal shutdown, and an adjustable current limit. | It is open loop with no position feedback, so lost steps go undetected and the joint needs a homing switch at power up, and the coils draw current continuously while holding. |


**Choice:** Option 1: Hitec HS-485HB standard servo

**Reason:** The HS-485HB is the best match for the Driver PIC 1 architecture. Its internal closed loop position control means the PIC only needs one pin, and it runs from a 4.8–6 V supply. The stepper option (Option 2) is the most inexpensive motor, but the DRV8825 needs at least 8.2 V, which forces a second different voltage power rail and regulator, and the 280 g motor is about six times heavier than the servo for similar torque. 

---

**Diagnostic Display (leg status)**

1. 2.42 inches 128x64 IIC I2C OLED Display Module (Amazon)

    ![](OLED.jpg)

    * Price: $15.59
    * [ 2.42 Inches I2C OLED Display Module on Amazon](https://a.co/d/0i3j9NDr)
    * [Oled Display Datasheet](https://manuals.plus/asin/B0G2RFLG1L.pdf)

    | Pros | Cons |
    | ---- | ---- |
    | Large 2.42-inch, 128×64 display provides clear text and enough space for angles, status, and fault messages. | The display controller requires more code to run.|
    | Uses only four I²C connections: VCC, GND, SDA, and SCL. | It is larger and more expensive than common 0.96-inch OLED modules. |
    | Supports 3–5 V power and provides bright, high contrast graphics without a backlight. | Static images displayed for long periods can cause pixel dimming or burn in. |
   
2. Adafruit Standard 16×2 character LCD

    ![](DISPLAY-16X2.jpg)

    * Price: $9.95
    * [Adafruit Standard LCD 16×2 (ADA181) product page](https://www.adafruit.com/product/181)
    * [Adafruit Standard LCD 16×2 Display Code Datasheet](https://cdn-shop.adafruit.com/datasheets/HD44780.pdf)
    * [Adafruit Standard LCD 16×2 Display Wiring Datasheet](https://cdn-shop.adafruit.com/product-files/181/p181.pdf)

    | Pros | Cons |
    | ---- | ---- |
    | Adafruit provides a datasheet with pin locations and the HD44780 command set datasheet. | It is text-only (16 characters × 2 rows), so it cannot show graphics or a compact status layout. |
    | The single-row 0.1" header suits breadboards and through-hole boards. | It needs multiple digital lines in 4-bit mode (versus two for an I2C OLED). Adding the I2C backpack would reduce the pins but add cost and put it on the I2C bus. |
    | The Liquid Crystal is easy to program with well documented user guides, also it avoids the OLED frame buffer issue. | A contrast potentiometer and backlight resistor are needed, and the backlight draws current continuously. |
    | The blue LED backlight can be dimmed with a resistor or PWM and uses much less power than backlights. | The module is physically larger than the OLED. |

**Choice:** Option 1: 2.42 inches 128x64 IIC I2C OLED Display Module

**Reason:** The OLED can show multiple lines of leg status (commanded angle, measured status, fault flags) and simple graphics, which the 16×2 LCD cannot. It needs only two signal pins, whereas the LCD needs six or more

---

## Final PIC Pin Connection Plan

| PIC pin | MCC function | Connection and use |
|---|---|---|
| RC2 | PWM1OUT1 | Servo PWM signal through R1 to J2 pin 1 |
| RB1 | I2C1 SCL1 | OLED clock; J3 pin 3 |
| RB2 | I2C1 SDA1 | OLED data; J3 pin 4 |
| RF0 | UART1 RX | Receives angle commands from the main controller; J4 pin 2 |
| RF1 | UART1 TX | J4 pin 1; configured, but not used by the current servo-control firmware |
| RF4 | GPIO output | D1 blue status LED through its resistor |
| RF7 | GPIO input | SW1 manual test button |
| RA0 | ANA0 | 10 kΩ potentiometer wiper; present on the PCB but not read by the current firmware |
| RC5 | Spare GPIO | J5 pin 2 |
| RC4 | Spare GPIO | J5 pin 3 |

The potentiometer's outer terminals connect to +5 V and ground, and its center wiper connects to RA0/ANA0. The current servo-control firmware does not read this analog input.

## MCC Peripheral Configuration

| MCC peripheral | Configuration |
|---|---|
| UART1 | RF0 is RX and RF1 is TX. The main controller's TX connects to RF0. |
| PWM1 16-bit | PWM1OUT1 is assigned to RC2; configured for a 50 Hz servo signal. |
| I2C1 Host | I2C1 selected as the host dependency; 100 kHz bus; RB1 is SCL1 and RB2 is SDA1. |
| ADC | ANA0 on RA0 is available for the potentiometer; the current servo-control firmware does not read it. |
| GPIO | RF7 is the SW1 input; RF4 is the D1 output. |

In the current code, pressing SW1 commands 90° while the button is held and briefly flashes D1 when the press is detected. UART angle commands are received on RF0 when the button is not being held.

## Peripheral Connector Wiring

| Connector | Pin | Connection |
|---|---:|---|
| J2 Servo | 1 | Servo PWM from RC2 through R1 |
| J2 Servo | 2 | +5V_SERVO from JP1 |
| J2 Servo | 3 | Ground |
| J3 OLED | 1 | Ground |
| J3 OLED | 2 | Main +5 V |
| J3 OLED | 3 | I²C SCL from RB1 |
| J3 OLED | 4 | I²C SDA from RB2 |
| J4 UART | 1 | RF1 UART1 TX |
| J4 UART | 2 | RF0 UART1 RX |
| J5 Expansion | 1 | Ground |
| J5 Expansion | 2 | RC5 |
| J5 Expansion | 3 | RC4 |
| J5 Expansion | 4 | Main +5 V |

The HS-485HB servo is powered by a separate LM7805 regulator. Jumper 1 allows the servo supply to be disconnected during testing. The OLED and PIC development board use the main regulated +5 V supply. The logic and servo supplies share a common ground. The Curiosity Nano VTG connection receives the main regulated +5 V rail.
