# Developer Setup & Project Conventions
_Last updated: 2026-02-19 • Owner: Desmond_

## Prereqs
- Android Studio Giraffe+ • Android SDK 34 • JDK 17 
- Google Play Services + Emulator with Google APIs

## Get the code
```bat
git clone https://github.com/DesmondDTD/Tourist-Treasure-Hunt.git
cd Tourist-Treasure-Hunt
gradlew.bat assembleDebug
```

## Run
- Open in Android Studio → **Sync** → Run on emulator or device.
- Grant location permission at first launch.
- Command-line (macOS/Linux): `./gradlew assembleDebug`
- Command-line (Windows): `gradlew.bat assembleDebug`

## Test
- **Unit tests:** `./gradlew testDebugUnitTest`
- **UI tests (instrumented):** `./gradlew connectedDebugAndroidTest`
- **CI:** GitHub Actions runs assemble, lint, unit/UI tests on pull requests.

## GPS Emulation
- Emulator → **Extended controls → Location**: set `lat/lon` to test clue promotions (WIP ATM).
- Tip: start far (> 3000 m), then step closer (≈1000 m → ≈250 m) to trigger tier promotion.

## Offline cache verification
- First run seeds cache from `assets/locations_hints.json`.
- Turn off network / airplane mode -> relaunch -> hunt should still load (cached JSON).
- If you changed JSON structure/content in a way that breaks parsing: bump `SCHEMA_VERSION` in `HuntDataStore` or uninstall/reinstall the app to clear stale cache.

## Project layout
app/src/main/java/com/example/touriststreasurehunt/
- ui/    # Compose screens
- model/ # data classes + JSON DTOs
- data/  # cache/loader, repositories, persistence (DataStore)

## .gitignore (kept)
Android defaults. **Do not commit** keystores or `local.properties`.