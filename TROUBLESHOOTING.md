# Troubleshooting

## The hotspot is missing or connection is refused

1. Keep the board powered, wait for the startup animation to finish, and refresh the phone's Wi-Fi list.
2. Check the SSID and password shown on the device. The defaults are `Coke` and `Coke0521`.
3. Forget the saved network on the phone and reconnect with the exact password.
4. Check the USB cable, power source, and connections if the device repeatedly restarts.

This firmware calls `WiFi.setTxPower(WIFI_POWER_8_5dBm)` after starting the hotspot. It improved visibility and connection on the tested C3 Super Mini. It is reapplied after every reset. Similar board-specific reports are documented in [Espressif's issue tracker](https://github.com/espressif/arduino-esp32/issues/6551).

If the phone warns that the network has no Internet, choose to stay connected and enter `http://192.168.4.1` directly in the address bar.

## The display is black

First try the controller's display on/off button and an eye-mode button. If the page still works but the display does not light, disconnect USB before checking VCC → 3.3 V, GND → GND, and BL → GPIO 3. Check both ends for loose connections. A lit board power LED alone does not confirm display power.

## Canvas changes the background

The fork uses the current device background when Canvas is opened, rather than the older web page's separate default. After uploading this version, reload the controller page to replace any old JavaScript still open on the phone.

The phone and physical TFT can render colors differently; matching their digital background values does not calibrate the two displays.

## The drawing disappears after finishing

Use **keep on screen** to close the editor while retaining the drawing. Reopening Canvas in the same page preserves the preview. Selecting an eye mode replaces the picture; entering Canvas after that begins a fresh drawing.

Drawings are not stored in flash. Resetting or removing power clears them. Reloading the browser also clears its local preview, even if the device still shows the drawing.

## The phone color picker does not open

The controller uses a native HTML color input. Availability can vary with the browser or embedded browser. Try a regular phone browser. The Canvas background fix works without opening the picker.
