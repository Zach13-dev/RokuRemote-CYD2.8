# CYD Roku Remote firmware

Target board: common ESP32-2432S028R 2.8-inch CYD with ILI9341 display and XPT2046 resistive touch.

## Build
1. Install VS Code and PlatformIO.
2. Open this folder as a PlatformIO project.
3. In `platformio.ini`, build environment `cyd-28`.
4. Build and upload. PlatformIO writes the firmware to `.pio/build/cyd-28/firmware.bin`.

## First boot
1. Power the CYD. It creates a Wi-Fi setup access point named `CYD-Roku-Setup` if it has no saved Wi-Fi credentials.
2. Connect a phone/computer to that AP and use the Wi-Fi portal to enter the same network used by the Roku TV.
3. Tap the top name area to rediscover the Roku.

## Notes / limitations
- Roku ECP must be enabled/available on the TV and the CYD and Roku must be on the same local network. Guest Wi-Fi / client isolation can block discovery and control.
- The Power button sends `PowerOff`; power-on support depends on the Roku TV and network standby settings. A reliable universal power toggle is not available through ECP on every model.
- Volume keys are supported only on Roku TVs and compatible devices.
- Touch calibration differs among CYD batches. If touches are misplaced, adjust `TOUCH_MIN_X`, `TOUCH_MAX_X`, `TOUCH_MIN_Y`, and `TOUCH_MAX_Y` in `src/main.cpp`.
- This project targets the common ILI9341 + XPT2046 CYD pinout. Other 2.8-inch CYD revisions may need different display/touch drivers or pin definitions.
