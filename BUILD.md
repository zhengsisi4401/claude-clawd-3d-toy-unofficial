# Build and upload

## Tested configuration

| Component | Version / setting |
| --- | --- |
| Board | ESP32-C3 Super Mini, 4 MB flash |
| Arduino board selection | ESP32C3 Dev Module |
| ESP32 board package | 3.3.13 |
| Adafruit GFX Library | 1.13.0 |
| Adafruit ST7735 and ST7789 Library | 1.12.0 |
| Adafruit BusIO | 1.17.4 |
| USB CDC On Boot | Enabled |
| CPU frequency | 160 MHz |
| Upload speed | 921600 |
| Display SPI speed | 40 MHz |

These are the versions used for the local build and hardware uploads. Other versions have not been verified for this fork.

## Arduino IDE

Add the official ESP32 board index in Preferences if needed:

```text
https://espressif.github.io/arduino-esp32/package_esp32_index.json
```

Install the board package and display libraries, open `clawd_mochi.ino`, and select the settings above. Use a USB data cable and choose the port that appears when the board is connected.

## Arduino CLI

For CLI builds, first copy `clawd_mochi.ino` into a folder named `clawd_mochi`. Run the following commands from that folder's parent after installing Arduino CLI:

```sh
arduino-cli core update-index --additional-urls https://espressif.github.io/arduino-esp32/package_esp32_index.json
arduino-cli core install esp32:esp32@3.3.13 --additional-urls https://espressif.github.io/arduino-esp32/package_esp32_index.json
arduino-cli lib install "Adafruit GFX Library@1.13.0" "Adafruit ST7735 and ST7789 Library@1.12.0" "Adafruit BusIO@1.17.4"
arduino-cli compile --fqbn esp32:esp32:esp32c3:CDCOnBoot=cdc,CPUFreq=160,UploadSpeed=921600 clawd_mochi
arduino-cli board list
```

Then upload, replacing `YOUR_PORT` with the port reported for your board:

```sh
arduino-cli upload --fqbn esp32:esp32:esp32c3:CDCOnBoot=cdc,CPUFreq=160,UploadSpeed=921600 --port YOUR_PORT clawd_mochi
```

On Windows this is typically a `COM` port. If automatic upload entry fails, hold **BOOT**, press and release **RST**, then release **BOOT** and retry. After upload, release all buttons and press **RST** if needed.

## Validation performed

- The current firmware compiled successfully with the configuration above.
- Uploads completed with written-data hash verification.
- The assembled device was reported working with the `Coke` hotspot after the final update.
- Frontend regression checks covered background synchronization, keeping artwork when closing Canvas, preserving the preview on reopening, and leaving the editor open after a failed network request.

This is validation on one assembled board, not a guarantee for every display module, phone browser, or board revision.
