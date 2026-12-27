# Hardware

This document describes the parts used in this build and what still needs to be verified. For connections, see [WIRING.md](WIRING.md).

## Components

| Component | Known | Not yet confirmed |
|---|---|---|
| ESP32-C3 SuperMini | Programs over USB from the Arduino IDE | Board manufacturer, onboard regulator, 5V pin input range |
| 1.3-inch OLED, 128 x 64 | Works over I2C with the U8g2 SH1106 driver, powered from the 5V pin | Controller marking, rated supply voltage, I2C pull-up voltage |
| 3.7 V LiPo cell | Nominal voltage | Capacity, maximum charge current, built-in protection |
| TP4056 charging module | Module type | Exact variant, protection circuit, charge current |
| SPDT slide switch ([product page](https://robocraze.com/products/slide-switch-3-pin-2-way-spdt)) | Tested and working | Current rating against the watch's peak load |
| Push button or touch sensor | Intended as user input | Which part will be used, and its GPIO |

SuperMini boards are made by several manufacturers and their parts vary. Check the markings on your own board rather than relying on a generic pinout or datasheet.

There is no external real-time clock (RTC) in this build.

## Open verification items

Please resolve these before publishing a final power schematic. If you have a measurement or a clear photo of the markings, see [CONTRIBUTING.md](CONTRIBUTING.md).

| # | Item | How to verify | Why it matters |
|---|---|---|---|
| 1 | TP4056 module variant | Photograph both sides. Look for OUT+ and OUT- pads and protection ICs, commonly marked DW01 and 8205. | Without protection, the cell can be over-discharged or shorted. |
| 2 | Charge current | Read the resistor on the TP4056 PROG pin. 1.2 kΩ sets about 1 A. | Charging faster than the cell allows is a fire risk. |
| 3 | Cell capacity and charge limit | Read the cell label and its datasheet. | Needed to choose the PROG resistor. |
| 4 | ESP32 regulator and 5V pin | Read the regulator marking and find its datasheet. | Sets the minimum usable input voltage and peak current. |
| 5 | USB to 5V pin path | With power disconnected, check for a direct connection or a diode between USB VBUS and the 5V pin. | A direct connection can feed USB voltage into the battery circuit. |
| 6 | OLED supply voltage | Check the seller's specification and whether the module has a regulator. | 5 V operation is not safe for every module. |
| 7 | OLED I2C voltage | Disconnect SDA and SCL from the ESP32, power the module from 5 V, and measure both lines to GND. | ESP32-C3 GPIOs are 3.3 V and are not 5 V tolerant. |
| 8 | OLED controller | Check the seller's specification or module marking. | SH1106 is currently inferred from the working driver. |
| 9 | Input component and GPIO | Choose the part and test it. | No input pin is defined. |
