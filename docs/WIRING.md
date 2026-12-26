# Wiring

Disconnect USB and the battery before changing any connection.

| Section | Status |
|---|---|
| [OLED display](#oled-display) | Tested on this build |
| [Button or touch sensor](#button-or-touch-sensor) | Not assigned |
| [Battery and power](#battery-and-power) | **Not verified** |

## OLED display

| OLED pin | ESP32-C3 SuperMini pin | Function |
|---|---|---|
| GND | GND | Ground |
| VCC | 5V | Power |
| SCK | GPIO 9 | I2C clock (SCL) |
| SDA | GPIO 8 | I2C data (SDA) |

The clock pin is labeled SCK, but the display uses I2C, not SPI. Pin order varies between OLED modules, so follow the printed labels.

### Check the voltage first

This display worked with VCC connected to 5V. That does not mean every 1.3-inch OLED supports it.

- Confirm that your module accepts 5 V. If it is rated for 3.3 V only, use the 3V3 pin.
- Confirm that SDA and SCL are not pulled up to 5 V. ESP32-C3 GPIOs are not 5 V tolerant, and a display that appears to work can still be overstressing them.

The measurement is described in [HARDWARE.md, item 7](HARDWARE.md#open-verification-items). The original project powers its display from 3.3 V.

### Notes on GPIO 8 and GPIO 9

Both are ESP32-C3 strapping pins, which means the chip reads them at reset to choose its boot mode. SuperMini boards also commonly connect them to onboard parts.

| Pin | Also used for | Effect on this build |
|---|---|---|
| GPIO 8 | Strapping pin, usually the onboard LED | The LED may flicker during display traffic. |
| GPIO 9 | Strapping pin, BOOT button | Pressing BOOT while the watch runs interrupts the display. If the line is held low at reset, the board enters download mode instead of starting the firmware. |

This wiring works on the current build. If the board starts unreliably, disconnect the display and test again.

## Button or touch sensor

No GPIO has been chosen or tested. The original project uses GPIO 2 for a button and GPIO 3 for a touch sensor. If you follow it, note that GPIO 2 is also a strapping pin, so holding the button during reset may affect startup.

## Battery and power

> **Warning: LiPo cells can catch fire if they are shorted, punctured, overcharged, or charged too quickly.**
>
> - Check polarity with a multimeter before connecting the cell. Wire colors are not always reliable.
> - Do not solder directly to the cell, and insulate every exposed joint.
> - Do not leave a charging cell unattended, and do not charge the watch while wearing it.
> - Stop using a cell that is swollen, damaged, or hot.

### Intended connections (not verified)

| From | To |
|---|---|
| Battery positive | TP4056 B+ |
| Battery negative | TP4056 B- |
| TP4056 OUT+ | SPDT switch, middle terminal (COM) |
| SPDT switch, one outer terminal | ESP32 power input, **method not yet decided** |
| SPDT switch, other outer terminal | Not connected |
| TP4056 OUT- | ESP32 GND |

On modules with a protection circuit, take ground from OUT- and not B-. Connecting the ESP32 to B- bypasses the protection.

### Problems to solve first

**1. Input voltage.** A LiPo cell ranges from about 4.2 V when full to about 3.0 V when empty. The ESP32-C3 needs a stable 3.3 V supply. When the 5V pin feeds a linear regulator, the input must stay above 3.3 V plus the regulator's dropout. A raw cell will fall below that before it is empty, and Wi-Fi current peaks make the drop worse.

Options to evaluate:

| Option | Consideration |
|---|---|
| Boost converter to 5 V, into the 5V pin | Works across the full cell range, but adds size and idle current |
| Buck-boost converter to 3.3 V, into the 3V3 pin | Works across the full cell range, but bypasses the onboard regulator and must not be powered together with USB |
| Cell output directly into the 5V pin | Only if the regulator's datasheet and load tests support it; part of the cell's capacity may be unusable |

**2. USB and battery connected together.** On many boards, the 5V pin is connected to USB power. If USB is plugged into the ESP32 while the switch is on, 5 V may flow back through OUT+ to the cell, outside the charger's control. Until this is resolved, disconnect the battery circuit before connecting USB to the ESP32.

**3. Charge current.** Many TP4056 modules are set to about 1 A with a 1.2 kΩ PROG resistor. A common LiPo guideline is no more than 1C, or 1 A for a 1000 mAh cell, but the cell's datasheet takes priority. For example, 1 A into a 110 mAh cell, the size shown in the original project's diagram, is about 9C. Change the PROG resistor to suit your cell before charging it.

**4. Using the watch while charging.** A basic TP4056 module has no power path management. The watch's load can prevent the charger from detecting the end of the charge. Switch the watch off while charging.

Do not label this circuit as final until the related items in [HARDWARE.md](HARDWARE.md#open-verification-items) are resolved.
