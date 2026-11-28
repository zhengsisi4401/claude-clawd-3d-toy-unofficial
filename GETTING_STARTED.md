# First build and everyday use

This guide covers the tested ESP32-C3 Super Mini + 1.54-inch ST7789 240×240 SPI configuration. Start with the electronics accessible, test the display and controller, and then fit everything into the printed enclosure.

## 1. Check the parts and connections

You need the development board, display, eight short connecting wires, a USB-C **data** cable, and a computer for the first firmware upload. The enclosure and mounting hardware are described in the [upstream assembly guide](README.upstream.md#assembly-tips).

- If the board or display has loose header strips, solder the headers before using plug-in jumper wires. Pins resting loosely in unsoldered holes are not a reliable connection.
- Disconnect USB while wiring or reseating connections.
- Follow the [pin-position diagram](README.md#pin-position-diagram). It shows the **back of the board**, USB-C at the top.
- Display **VCC goes to 3.3 V**; display **BL goes to GPIO 3**. These are different board pins.
- Display **RST/RES goes to GPIO 2**, not to a reset button. The board's RST button restarts the microcontroller.
- Display **SCL goes to GPIO 8** and **SDA to GPIO 10**. This display uses SPI despite those pin labels.

Before applying power, check all eight connections against the table and make sure adjacent exposed connections do not touch.

## 2. Prepare Arduino IDE

1. Install [Arduino IDE](https://www.arduino.cc/en/software).
2. In Preferences, add the ESP32 package-index URL shown in [BUILD.md](BUILD.md#arduino-ide).
3. Open Boards Manager and install **esp32 by Espressif Systems**. The tested version is **3.3.13**.
4. In Library Manager, install **Adafruit GFX Library** and **Adafruit ST7735 and ST7789 Library**, including the dependencies offered by the manager.
5. Open [clawd_mochi.ino](clawd_mochi.ino). Accept Arduino IDE's prompt to put it in a folder called `clawd_mochi`, if shown. The sketch and its containing folder must have matching names.

Use the [tested board settings](BUILD.md#tested-configuration), particularly **ESP32C3 Dev Module** and **USB CDC On Boot: Enabled**.

## 3. Upload the firmware

1. Connect the board to the computer with the USB data cable.
2. Select the port that appears for the board. The port name is computer-specific; do not assume a port number from someone else's instructions.
3. Click **Upload** and keep the cable connected until writing and verification finish.
4. Allow the board to restart. If it stays in download mode or does not show the startup sequence, release BOOT and press **RST** once.

If no usable port appears, try another data cable or USB port. A cable can provide enough power to light an LED while lacking the data connection needed for uploading. For manual BOOT/RST entry, see [BUILD.md](BUILD.md#arduino-cli).

The tested firmware shows startup graphics, followed by a screen with Wi-Fi credentials and the controller address. It waits for controller input; this screen alone does not test all display connections or guarantee that a phone can connect.

## 4. Connect a phone

1. Wait for the startup graphics to finish.
2. Open the phone's Wi-Fi settings and connect to **`Coke`**.
3. Enter **`Coke0521`**. Both values start with an uppercase **C**.
4. If the phone reports no Internet access, choose to remain connected.
5. Open a regular browser and type **`http://192.168.4.1`** into its address bar. Use `http`, not `https`.

The device creates its own local Wi-Fi network. It does not require your home router, an app, an account, or an AI API key for these features. Once firmware is uploaded, USB provides power; the computer does not need to remain connected for normal play.

## 5. Check the display before closing the enclosure

| Check | Expected behavior |
| --- | --- |
| Select **Normal eyes** | The normal-eye animation runs, then holds its final frame. |
| Select **Squish eyes** | The happy-eye animation runs. |
| Toggle **Display on/off** | The backlight turns off or on. Turn it back on after testing. |
| Open **Canvas** from an eye mode | The eyes disappear; the same background remains as a blank canvas. |
| Draw a short line and lift your finger | The completed stroke appears on the device. |
| Tap **keep on screen** | The editor closes and the artwork remains visible. |
| Reopen **Canvas** in the same page | The existing drawing and preview remain, so you can continue. |
| Close the editor, then select an eye mode | The eyes replace the artwork. |

The firmware sends a stroke to the display **when you lift your finger or release the mouse**. The phone preview moves while you draw; a stroke does not have to appear on the TFT continuously while your finger is still down.

## 6. Understand Canvas controls

- **Pen color** changes the color used for subsequent strokes.
- **BACKGROUND** changes the background. In this implementation it also clears the existing drawing; choose the background before starting artwork you want to keep.
- **clear** erases the current drawing while retaining the selected background.
- **keep on screen** closes editing without selecting another display mode. It does not write an image to flash or download a file to the phone.
- Selecting an eye mode replaces the artwork. Returning to Canvas after switching away starts a fresh canvas with the current background.

Some phone or embedded browsers may not open the native color picker. The automatic background synchronization works without the picker. If you want to choose another color, try a regular browser; replacing the native picker is not part of this version.

## 7. What survives a reset?

| Item | After RST or a power cycle |
| --- | --- |
| Uploaded firmware and code fixes | Remain installed. |
| Wi-Fi name and password defined in the sketch | Reload from the firmware. |
| 8.5 dBm Wi-Fi transmit-power setting | Is applied again during startup. |
| Current drawing | Is cleared. |
| Background and animation speed selected in the page | Return to firmware defaults. |
| Display backlight | Starts on. |

RST restarts the installed program. It does not undo the fixes or restore the original upstream firmware. Replacing the installed program requires another upload.

The phone preview belongs to the current page. Closing or refreshing that page loses its drawing preview, even if the powered device still shows the artwork. Reload the controller after a firmware update so that the phone uses the new interface before starting another drawing.

## 8. Change credentials or customize the eyes

Edit these constants in `clawd_mochi.ino`, then compile and upload again:

```cpp
const char* AP_SSID = "Coke";
const char* AP_PASS = "Coke0521";
```

For simple settings, use ASCII letters and digits. Keep the SSID within 32 bytes and the Wi-Fi password between 8 and 63 characters. The screen reads these constants, so its credentials update with them. Your phone will need to reconnect after a change.

The defaults are visible in this public repository. Choose your own password before using the device somewhere you want to restrict access.

Eye size and placement are controlled by `EYE_W`, `EYE_H`, `EYE_GAP`, `EYE_OX`, and `EYE_OY` near the top of the sketch. Save a working source copy before experimenting, and change one setting at a time.

## 9. Feature boundaries

- The eye animations run when selected; autonomous continuous idle animation has not been added.
- The **Claude Code** view is a visual terminal-style feature. It does not run Claude Code or connect to an AI model.
- There is no flash-backed drawing gallery or wireless firmware uploader in this version.
- Wi-Fi reliability improvements were tested on one assembled board. A poor cable, loose connection, different module revision, or a phone's network behavior can still require troubleshooting.

## 10. If something goes wrong

Use [TROUBLESHOOTING.md](TROUBLESHOOTING.md) first. If the controller seems unresponsive while the phone is connected, opening `http://192.168.4.1/state` should return JSON from the running web server; that tests the HTTP connection, not the screen's wiring.

When reporting a problem, include the board and display model, board-package version, phone/browser, steps taken, and what appeared on the screen. A clear photo of the wiring and a short reproduction sequence are more useful than only “it does not work.” Do not include a personal Wi-Fi password or other private credentials in a public issue.
