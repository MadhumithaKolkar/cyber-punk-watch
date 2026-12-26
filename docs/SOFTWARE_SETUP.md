# Software Setup

The watch firmware has not been added to this repository yet. This guide sets up the tools and uses two small sketches to test the display and Wi-Fi separately.

The test sketches use the display configuration confirmed on this build. The sketches themselves have not yet been compiled or run on hardware.

> Disconnect the battery circuit before connecting USB to the ESP32. See [Battery and power](WIRING.md#battery-and-power).

## Requirements

| Software | Purpose | Source |
|---|---|---|
| Arduino IDE | Editing and uploading | [arduino.cc](https://www.arduino.cc/en/software) |
| esp32 by Espressif Systems | Board support, includes `Wire`, `WiFi`, and `time.h` | Boards Manager |
| U8g2 by oliver (olikraus) | OLED display | Library Manager |

The versions used in this build have not been recorded.

## Set up the Arduino IDE

1. Open the IDE preferences and add this to **Additional boards manager URLs**:

   ```text
   https://espressif.github.io/arduino-esp32/package_esp32_index.json
   ```

2. Open **Tools > Board > Boards Manager**, search for `esp32`, and install **esp32 by Espressif Systems**.
3. Open **Tools > Manage Libraries**, search for `U8g2`, and install the library by oliver.
4. Connect the ESP32-C3 with a USB data cable.
5. In the **Tools** menu, set:

   | Setting | Value |
   |---|---|
   | Board | ESP32C3 Dev Module |
   | USB CDC On Boot | Enabled |
   | Port | The port that appears when the board is connected |

## Upload a sketch

1. Select **Verify** to compile.
2. Select **Upload**.
3. Open the Serial Monitor at 115200 baud.
4. If the sketch does not start, press RESET.

### Enter download mode manually

If the port is missing or the upload fails:

1. Hold BOOT.
2. Press and release RESET.
3. Release BOOT.
4. Select the port again and upload.
5. Press RESET after the upload finishes.

## Display test

Connect the display as shown in [WIRING.md](WIRING.md#oled-display), then upload:

```cpp
#include <Wire.h>
#include <U8g2lib.h>

U8G2_SH1106_128X64_NONAME_F_HW_I2C display(U8G2_R0, U8X8_PIN_NONE);

void setup() {
  Wire.begin(8, 9);  // SDA, SCL
  display.begin();

  display.clearBuffer();
  display.setFont(u8g2_font_6x10_tf);
  display.drawStr(0, 20, "cyberpunk-watch-v1");
  display.drawStr(0, 40, "Display OK");
  display.sendBuffer();
}

void loop() {}
```

The display should show two lines of text.

## Wi-Fi configuration

The ESP32-C3 supports 2.4 GHz networks only.

Create a file named `secrets.h` in the same folder as your sketch:

```cpp
#pragma once

#define WIFI_SSID "your-network-name"
#define WIFI_PASSWORD "your-password"
```

This repository's `.gitignore` excludes `secrets.h`. Never commit real credentials.

## Wi-Fi test

This sketch checks Wi-Fi and time synchronization without the display. It stops waiting after 20 seconds and prints the reason code.

```cpp
#include <WiFi.h>
#include <time.h>
#include "secrets.h"

void setup() {
  Serial.begin(115200);
  delay(2000);

  WiFi.mode(WIFI_STA);

  Serial.println("Networks found:");
  int count = WiFi.scanNetworks();
  for (int i = 0; i < count; i++) {
    Serial.printf("  %s (%d dBm)\n", WiFi.SSID(i).c_str(), (int)WiFi.RSSI(i));
  }

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
  // If the connection fails, uncomment the next line and try again.
  // WiFi.setTxPower(WIFI_POWER_8_5dBm);

  unsigned long start = millis();
  while (WiFi.status() != WL_CONNECTED && millis() - start < 20000) {
    delay(500);
    Serial.print(".");
  }
  Serial.println();

  if (WiFi.status() != WL_CONNECTED) {
    Serial.printf("Wi-Fi failed, status %d\n", (int)WiFi.status());
    return;
  }
  Serial.println("Wi-Fi connected");

  configTime(19800, 0, "pool.ntp.org", "time.nist.gov");

  struct tm now;
  if (getLocalTime(&now, 10000)) {
    Serial.println(&now, "Time: %Y-%m-%d %H:%M:%S");
  } else {
    Serial.println("Time synchronization failed");
  }
}

void loop() {}
```

### Wi-Fi does not connect

This is the current known issue: the watch stays on `SMARTWATCH PRO - Connecting...`. The cause has not been confirmed. Work through these checks in order:

1. **Is your network in the scan list?** If not, check that the router or phone hotspot is using 2.4 GHz, and move closer. On an iPhone hotspot, turn on **Maximize Compatibility**.
2. **Are the credentials exact?** Names and passwords are case-sensitive.
3. **Does lower transmit power help?** Uncomment the `setTxPower` line, which must come after `WiFi.begin()`. Users of some SuperMini boards [report that this fixes connection failures](https://forum.arduino.cc/t/no-wifi-connect-with-esp32-c3-super-mini/1324046).
4. **Is the power supply stable?** Use USB power, and try another cable and port. Look for `Brownout detector was triggered` in the Serial Monitor.
5. **Is the network compatible?** Try a WPA2 phone hotspot. Networks with a login page or enterprise sign-in will not work with this sketch.
6. **Is the antenna clear?** Keep wires, metal, the battery, and the display away from the antenna end of the board.

Common status codes:

| Code | Meaning |
|---|---|
| 1 | Network not found |
| 4 | Connection failed |
| 6 | Disconnected, often an authentication or signal problem |

If this sketch connects but the watch firmware does not, the problem is in the firmware. Firmware should also limit how long it waits, so that the watch does not stay on the connecting screen indefinitely.

## Time settings

```cpp
configTime(
    19800,           // GMT offset in seconds (UTC +05:30)
    0,               // Daylight saving offset in seconds
    "pool.ntp.org",
    "time.nist.gov"
);
```

The default is India Standard Time. For another time zone, multiply its UTC offset in hours by 3600. For example, UTC +01:00 is `3600`.

Wi-Fi is required to set the time. There is no external RTC, so the time is lost when power is removed.
