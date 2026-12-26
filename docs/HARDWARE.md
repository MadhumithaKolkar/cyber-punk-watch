# Hardware

This document describes the parts used in this build, how it differs from the original project, and what still needs to be verified. For connections, see [WIRING.md](WIRING.md).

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

## Differences from the original project

This comparison uses the [original README and its wiring diagrams](https://github.com/surajmaru/SMARTWATCH-PRO-V1). The original firmware source is no longer in its current file tree, so the software details come from sketches in its public commit history. The current prebuilt firmware may differ.

| Item | Original project | This build |
|---|---|---|
| OLED SDA | GPIO 5 | GPIO 8 |
| OLED SCL | GPIO 4 | GPIO 9 |
| OLED power | 3.3V pin | 5V pin |
| Display library | Adafruit GFX and Adafruit SH110X | U8g2 |
| Push button | GPIO 2 | Not assigned |
| Touch sensor | GPIO 3 (TTP223 in the diagram) | Not assigned |
| Power switch | Listed as a toggle switch, not shown in the diagrams | SPDT slide switch |
| Battery connection | Battery and ESP32 5V pin both joined at TP4056 B+ | Intended to use OUT+ and OUT-, not verified |
| Firmware distribution | Prebuilt, through a web flasher | Arduino sketch, not yet published here |

### What this means

- **The original prebuilt firmware does not match this wiring.** Its author states that it only works with the connections in the original diagram. To use it, you would need to rewire the display to match.
- **Do not copy the original battery wiring.** In the diagrams, the ESP32 is supplied from B+ and B- instead of OUT+ and OUT-. On modules with a protection circuit, this bypasses protection for the load.
- **Features of the original are not features of this build.** Weather, games, phone notifications, music controls, and the companion app belong to the original project.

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
