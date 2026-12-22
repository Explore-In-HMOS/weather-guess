# Weather Guess

Smart wearable (HarmonyOS watch) temperature guessing game. The home screen shows a rotating 3D Earth (glTF through ArkGraphics 3D), a difficulty picker and a Daily Challenge toggle; shaking the wrist (accelerometer) or tapping Start begins a 3-round game. Each round picks a city and a season from a built-in table, and the player sets a guess before a 10-second timer runs out; results give points, vibration feedback and a lotus flower 3D scene. Best score and cumulative stats are kept in preferences and shown on a stats screen. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder; `NavigationService` uses `@ObservedV2`/`@Trace` |
| SDK | Target 6.0.1(21), compatible 5.1.0(18) (`build-profile.json5`) |
| Kits | ArkGraphics 3D (`Scene`, loaded by dynamic `import()`), Sensor Service Kit (`sensor` accelerometer, `vibrator`), ArkData (`preferences` sync API), ArkUI animator |
| Permissions | `ohos.permission.ACCELEROMETER`, `ohos.permission.GYROSCOPE`, `ohos.permission.VIBRATE`. The first two list `FormAbility` in `usedScene`, which does not exist; the gyroscope is never read |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` root: `HomeScreen` as content, routes `Game` and `Stats` |
| `entry/src/main/ets/pages/HomeScreen.ets` | Earth scene, shake detection (`SHAKE_THRESHOLD` on accelerometer magnitude), difficulty and daily toggles |
| `entry/src/main/ets/pages/GameScreen.ets` | `WeatherGuessGame`: city table, seeded shuffle, timer, scoring, vibration, stats saving |
| `entry/src/main/ets/pages/StatsScreen.ets` | Reads the cumulative stats from preferences |
| `entry/src/main/ets/utils/SceneController.ets` | Loads a glTF scene, camera, light and animation; degrades when the 3D native library is missing (emulator) |
| `entry/src/main/ets/services/NavigationService.ets` | Singleton `NavPathStack` plus difficulty and daily mode shared between screens |
| `entry/src/main/ets/constants/Constants.ets` | Layout sizes, 3D colors, animator options |
| `entry/src/main/resources/rawfile/gltf/earth/`, `gltf/flower/` | Sketchfab models with `license.txt` (CC-BY-4.0, credit required) |

## How the game works

- 10 cities in `allCities`, each with four seasonal temperatures; `maxRounds = 3`.
- Daily mode seeds the shuffle with `YYYYMMDD`, so everyone gets the same cities that day; normal mode seeds with `Date.now()`.
- Scoring: exact guess 2 points, within 3 degrees 1 point, within the close window (difficulty 0/1/2: 8/6/4 degrees) "Not Bad!" with no points; timeout counts as a miss.
- Preferences file `weather_guess_prefs`: `best_score`, `games_played`, `total_score`, `total_correct`, `total_guesses`.
- `HomeScreen` and `WeatherGuessGame` are `@Component`s inside `Navigation`, so their `onPageHide` cleanup (sensor off, timer clear, scene destroy) is not called by the framework; use `NavDestination` lifecycle or `aboutToDisappear` for cleanup.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (target SDK 6.0.1(21)) and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Shake and vibration need a real watch; on the emulator the 3D scenes may not render. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Keep the `ArkGraphics3D` value import dynamic in `SceneController.ets`; a static import of `Scene` breaks module load on the emulator.
- Unsubscribe the accelerometer when leaving the home screen.
- Keep the model `license.txt` files with the glTF assets; CC-BY-4.0 requires crediting the authors.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
