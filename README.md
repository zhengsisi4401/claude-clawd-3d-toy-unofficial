<p align="center">
  <img src="assembled-toy.png" alt="An assembled orange desk companion with animated eyes alongside a second 3D-printed figure" width="420">
  <br>
  <em>The assembled desk companion and a second 3D-printed figure.</em>
</p>

# Claude & Clawd 3D Toy — Unofficial

An unofficial fan project: a small desk companion with animated eyes and a phone-controlled drawing canvas. Built with an ESP32-C3 Super Mini, a 1.54-inch ST7789 display, and a 3D-printed shell. Not affiliated with or endorsed by Anthropic.

This project is based on [Clawd Mochi by Yousuf Amanuel](https://github.com/yousifamanuel/clawd-mochi). It preserves the original animations and controller, with changes tested on one assembled ESP32-C3 Super Mini unit.

## Start here

- **First build:** [Step-by-step beginner guide](GETTING_STARTED.md) — wiring checks, Arduino setup, upload, phone connection, and a first-run test.
- **Build settings:** [Tested versions and Arduino CLI commands](BUILD.md).
- **Everyday use:** [Canvas behavior](GETTING_STARTED.md#6-understand-canvas-controls) and [what survives a reset](GETTING_STARTED.md#7-what-survives-a-reset).
- **Having trouble?** [Hotspot, screen, and Canvas troubleshooting](TROUBLESHOOTING.md).

## Improvements

- **Wi-Fi startup:** applies an 8.5 dBm transmit-power limit every time the device starts. This improved hotspot visibility and connection on the tested board; behavior may differ between board revisions.
- **Consistent Canvas background:** entering Canvas uses the current eye-mode background and removes the eyes, leaving a blank drawing surface. The phone reads the device's background color instead of replacing it with a separate default.
- **Keep artwork on screen:** the **keep on screen** button closes the editor while leaving the drawing on the display. Reopening Canvas in the same browser page lets you continue drawing.
- **Explicit view switching:** select an eye mode to replace the drawing with eyes. Opening Canvas after switching away starts a fresh canvas.
- **Synchronized Wi-Fi instructions:** the screen reads the network name and password from the same constants used by the hotspot.

## Hardware and wiring

Use an **ESP32-C3 Super Mini** and a **1.54-inch ST7789 240×240 SPI display**. Connect the eight wires with USB power disconnected.

| Display pin | ESP32-C3 pin |
| --- | --- |
| GND | GND / G |
| VCC | 3V3 / 3.3 |
| SCL | GPIO 8 |
| SDA | GPIO 10 |
| RST / RES | GPIO 2 |
| DC | GPIO 1 |
| CS | GPIO 4 |
| BL / BLK | GPIO 3 |

### Pin-position diagram

Look at the **back of the ESP32-C3 Super Mini**, with its printed board name facing you and the **USB-C connector at the top**. Pin numbers in the diagram identify GPIOs, not positions counted from an edge. Check the labels on your own board before connecting power.

<p align="center">
  <img src="wiring-en.png" alt="English wiring diagram: ESP32-C3 Super Mini back view with USB-C at the top; display GND to G, VCC to 3.3, CS to 4, BL to 3, RST to 2, DC to 1, SCL to 8, and SDA to 10" width="900">
</p>

[Full-resolution PNG](wiring-en.png) · [Scalable SVG](wiring-en.svg)

**VCC uses 3.3 V. GPIO 3 and the 3.3 V power pin are different pins.** Follow the GPIO numbers in this table, rather than matching the display's SDA/SCL labels to default I²C labels on a board diagram.

The original [3D-printable models](models/) and [assembly instructions](README.upstream.md#assembly-tips) are retained.

## Build photos

The cover and display bring-up photos were supplied by this fork's maintainer. Other images under `pics/` are retained from the upstream project.

<p align="center">
  <img src="display-bring-up.png" alt="The wired TFT display showing the startup graphic during an early bring-up test before enclosure assembly" width="360">
  <br>
  <em>Early display bring-up before fitting the electronics into the printed enclosure.</em>
</p>

## Install the firmware

1. Install Arduino IDE and **esp32 by Espressif Systems**.
2. Install **Adafruit GFX Library** and **Adafruit ST7735 and ST7789 Library**, including their dependencies.
3. Open [`clawd_mochi.ino`](clawd_mochi.ino). If Arduino IDE asks to move it into a folder named `clawd_mochi`, accept.
4. Select **ESP32C3 Dev Module**, enable **USB CDC On Boot**, and select the board's USB port.
5. Upload the sketch. Wait for upload verification and restart; press **RST** once if the program does not start automatically.

See [build instructions and tested versions](BUILD.md) for reproducible settings.

## Connect and play

After the startup animation, connect your phone to:

| Setting | Default |
| --- | --- |
| Wi-Fi name | `Coke` |
| Wi-Fi password | `Coke0521` |
| Controller | `http://192.168.4.1` |

The initial **C** in both the name and password is uppercase. This is a local hotspot without Internet access; choose to stay connected if your phone asks.

- **Normal eyes / Squish eyes:** play the original eye animations.
- **Claude Code:** open the original terminal-style display. This is a visual feature, not an AI service connection.
- **Canvas:** open a blank canvas using the current background, then draw with your finger.
- **keep on screen:** close the editor and leave the artwork visible.
- **clear:** erase the current drawing.
- **Display on/off:** toggle the display backlight.

To change the default hotspot credentials, edit `AP_SSID` and `AP_PASS` near the top of the sketch, then rebuild and upload. The password must contain 8–63 ASCII characters.

## Reset behavior and limitations

Pressing **RST** or reconnecting power reloads the firmware, default credentials, and Wi-Fi power setting. **Drawings are temporary and are cleared on restart.**

The drawing preview is held in the current browser page. Closing or refreshing that page does not reconstruct the artwork already shown on the device. Reopening Canvas without leaving the same page preserves the existing preview.

Native color-picker behavior depends on the phone browser. This version fixes the automatic background change when entering Canvas; it does not replace the browser's native color picker.

See [troubleshooting](TROUBLESHOOTING.md) for hotspot and display checks.

## Credits and licenses

Original project and assets: **Yousuf Amanuel / [yousifamanuel](https://github.com/yousifamanuel)**. The original README is preserved as [README.upstream.md](README.upstream.md).

- **Code:** MIT; the original copyright notice is preserved in [LICENSE](LICENSE).
- **Upstream 3D models and media:** CC BY-NC-SA 4.0, as stated by the upstream project. The MIT code license does not relicense those assets.
- **Build photographs:** supplied by this fork's maintainer; they are distinct from the upstream media.

This is an independent fan project and is not affiliated with or endorsed by Anthropic. Claude and Clawd are trademarks of Anthropic.
