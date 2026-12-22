# How To Make Compass App

SportWatch codelab for a compass screen: a rotating needle, the heading in degrees, a direction name, N/E/S/W marks and a calibrate button. The heading shown today is simulated: see "Current state of the heading". Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.0.1(13), target and compatible (`build-profile.json5`) |
| System modules | `@system.sensor` |
| Permissions | None |
| Devices | Listed as supported in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Sensor setup, simulated rotation, direction names, calibration |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | Dial, needle and labels; the needle rotates with `angle` |
| `entry/src/main/js/MainAbility/pages/index/index.css` | Dial lines, letters, button |

## Current state of the heading

- `startRandomRotation()` writes a random angle every 2 seconds. It starts in `onInit` and overwrites any sensor value. Remove it before working with real headings.
- The code calls `sensor.subscribe('orientation' | 'accelerometer' | 'magnetic', callback)`. `@system.sensor` has one function per sensor instead; for a heading use `subscribeCompass` and `unsubscribeCompass`. The surrounding empty `catch` blocks hide the failure.
- `getDirection(angle)` maps 0 to 360 degrees to eight names in 45 degree sectors.
- `handleCalibrate()` clears the stored readings and subscribes again after 300 ms. It does not store an offset.
- `needleStyle`, `accuracy` and `compassActive` are updated but not shown in `index.hml`.
- `startAccuracyMonitor()` starts an interval that `onDestroy` does not clear.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Set it up under File > Project Structure > Signing Configs before installing on a watch.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. The layout runs in the Previewer or emulator. A real heading needs the sensor changes above and a physical SportWatch. Setup: [Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator), [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Lite JS only: `@system.*` modules and HML components, no `@kit.*` imports, no ArkUI components.
- Unsubscribe sensors and clear every interval in `onDestroy`.
- If you add accelerometer readings, declare the matching permission in `config.json`.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of text in `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
