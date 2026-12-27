# cyberpunk-watch-v1

![The watch worn on a wrist, with an exposed wire frame and an OLED screen showing the time and date](docs/images/cyberpunk-watch-v1.jpg)

A DIY smartwatch built around the ESP32-C3 SuperMini and a 1.3-inch 128 x 64 OLED display. The firmware is written in the Arduino IDE and gets the time over Wi-Fi.

> **Project status: in development.** The display works. Wi-Fi connection is still being debugged, and the battery circuit has not been verified. The firmware sketch has not been added to this repository yet.

## Contents

- [Objectives](#objectives)
- [Features and status](#features-and-status)
- [Hardware](#hardware)
- [Wiring](#wiring)
- [Getting started](#getting-started)
- [Power architecture](#power-architecture)
- [Troubleshooting](#troubleshooting)
- [Future improvements](#future-improvements)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [Credits](#credits)
- [License](#license)

## Objectives

- Build a compact, working smartwatch from inexpensive, widely available modules.
- Show the time and date on a custom watch face.
- Run from a rechargeable battery.
- Document the build so that others can reproduce, modify, and extend it.

## Features and status

| Feature | Status |
|---|---|
| Programming the ESP32-C3 over USB | Working |
| OLED display and text rendering | Working |
| Startup screen | Working |
| SPDT slide switch | Switch tested; final power wiring not verified |
| Wi-Fi connection | Implemented, **not yet connecting** |
| NTP time synchronization | Implemented, blocked by the Wi-Fi issue |
| Clock and date watch face | Implemented, blocked by the Wi-Fi issue |
| Battery operation and charging | Designed, **not verified** |
| Push button or touch input | Planned, no GPIO assigned |

## Hardware

| Component | Description |
|---|---|
| Microcontroller | ESP32-C3 SuperMini |
| Display | 1.3-inch OLED, 128 x 64, I2C, SH1106 controller (assumed from the working driver) |
| Battery | 3.7 V rechargeable LiPo, capacity not yet specified |
| Charger | TP4056 module, exact variant not yet identified |
| Power switch | [3-pin, 2-way SPDT slide switch](https://robocraze.com/products/slide-switch-3-pin-2-way-spdt) |
| Input | Push button or touch sensor |

See [docs/HARDWARE.md](docs/HARDWARE.md) for component notes and the list of details that still need verification.

## Wiring

### 1. OLED to ESP32-C3 SuperMini

| OLED pin | ESP32-C3 pin |
|---|---|
| GND | GND |
| VCC | 5V (as currently tested) |
| SCK | GPIO 9 |
| SDA | GPIO 8 |

SCK is the I2C clock (SCL) and SDA is the I2C data line.

### 2. LiPo battery to TP4056

| Battery wire | TP4056 pin |
|---|---|
| Red (+) | B+ |
| Black (-) | B- |

### 3. TP4056 to toggle switch and ESP32

| From | To |
|---|---|
| TP4056 OUT+ | Switch middle pin (COM) |
| Switch outer pin (working side) | ESP32 5V input |
| Switch other outer pin | Not connected |
| TP4056 OUT- | ESP32 GND |

> **Warning:** The display wiring is tested. The battery wiring in tables 2 and 3 has not been electrically verified. Read [Power architecture](#power-architecture) before connecting a battery.

Read [docs/WIRING.md](docs/WIRING.md) before connecting anything. It covers the OLED voltage check and the battery warnings.

## Getting started

You need a computer with the [Arduino IDE](https://www.arduino.cc/en/software), a USB data cable, and a 2.4 GHz Wi-Fi network.

1. **Install board support.** Add the Espressif package URL to the Arduino IDE and install **esp32 by Espressif Systems**.
2. **Install the library.** In Library Manager, install **U8g2 by oliver (olikraus)**. `Wire`, `WiFi`, and `time.h` come with the ESP32 core.
3. **Select the board.** Choose **ESP32C3 Dev Module** and enable **USB CDC On Boot**.
4. **Test the display.** Upload the [display test sketch](docs/SOFTWARE_SETUP.md#display-test).
5. **Test Wi-Fi.** Put your network details in `secrets.h`, then upload the [Wi-Fi test sketch](docs/SOFTWARE_SETUP.md#wi-fi-test).

Full steps are in [docs/SOFTWARE_SETUP.md](docs/SOFTWARE_SETUP.md). The same upload steps will apply to the watch firmware once it is added to this repository.

## Power architecture

The intended power path is:

```text
LiPo cell <-> TP4056 module -> toggle switch (SPDT) -> ESP32-C3 5V input
```

> **Warning: this circuit is not verified. Do not build it as a finished design.**
>
> - A LiPo cell varies from about 3.0 V to 4.2 V. Whether it can reliably feed the ESP32 5V input directly depends on the board's regulator, which has not been checked.
> - Do not connect USB to the ESP32 while the battery circuit is also connected to its 5V pin. USB voltage could reach the battery.
> - Many TP4056 modules charge at about 1 A, which is too much for most watch-sized cells.
>
> See [Battery and power](docs/WIRING.md#battery-and-power) for details.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Stuck on `SMARTWATCH PRO - Connecting...` | The display is fine; Wi-Fi is not connecting. Follow the [Wi-Fi checklist](docs/SOFTWARE_SETUP.md#wi-fi-does-not-connect). |
| Blank display | Check the wiring, and make sure `Wire.begin(8, 9)` runs before `display.begin()`. |
| Shifted image or noise at the edge | The module may not use an SH1106. Check its controller. |
| No serial port | Use a USB data cable, then try [download mode](docs/SOFTWARE_SETUP.md#enter-download-mode-manually). |
| No Serial Monitor output | Enable **USB CDC On Boot** and upload again. |
| Time is lost after power off | Expected. There is no external RTC, so the watch needs Wi-Fi to set the time again. |

## Future improvements

These are ideas, not existing features:

- Offline fallback when Wi-Fi is unavailable
- Button or touch navigation
- Battery level display
- Display timeout and sleep modes to extend battery life
- Additional watch faces
- External RTC for timekeeping without Wi-Fi
- Enclosure and strap design

## Documentation

| Document | Contents |
|---|---|
| [HARDWARE.md](docs/HARDWARE.md) | Components and open verification items |
| [WIRING.md](docs/WIRING.md) | Display wiring, GPIO notes, battery safety |
| [SOFTWARE_SETUP.md](docs/SOFTWARE_SETUP.md) | IDE setup, test sketches, Wi-Fi and time settings |
| [CONTRIBUTING.md](docs/CONTRIBUTING.md) | How to report results and submit changes |

## Contributing

Contributions are welcome, especially measurements that settle an [open verification item](docs/HARDWARE.md#open-verification-items). See [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md).

## Credits

- [olikraus](https://github.com/olikraus/u8g2), author of the U8g2 display library
- [Espressif](https://github.com/espressif/arduino-esp32), maintainer of the ESP32 Arduino core

## License

The contents of this repository are released under the [MIT License](LICENSE).
