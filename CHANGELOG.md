# Changelog

## ESP32-C3 edition — 2026-11-29

### Changed

- Apply an 8.5 dBm Wi-Fi transmit-power limit at startup for the tested Super Mini board.
- Set the default hotspot to `Coke` with password `Coke0521`.
- Render hotspot instructions from the credential constants.
- Read the device's current background color through `/state`.
- Enter Canvas with the current eye background, clearing the eyes rather than changing the background.
- Close the Canvas editor without replacing artwork with eyes.
- Preserve the browser preview when reopening the editor in the same page.
- Keep the editor state unchanged when its open/close network request fails.
- Retain a single-file Arduino sketch at the repository root; document the matching-folder requirement for Arduino builds.
- Add English setup, build, reset-behavior, and troubleshooting documentation.

### Upstream

Based on `yousifamanuel/clawd-mochi` commit `0a8e9f6844c28b54f12ee280cf1b3dcbca4560e1`. Original code attribution, models, media, and README are retained.
