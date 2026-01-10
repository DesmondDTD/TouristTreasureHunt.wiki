# Developer Setup & Project Conventions
_Last updated: 2026-01-09 • Owner: Desmond_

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

## Project layout
app/src/main/java/com/example/touriststreasurehunt/
  ui/    # Compose screens
  model/ # data classes
  data/  # cache/loader, repositories

## .gitignore (kept)
Android defaults. **Do not commit** keystores or `local.properties`.

- Typical entries:
  - `.gradle/`, `**/build/`, `.cxx/`, `.externalNativeBuild/`
  - `.idea/`, `*.iml`, `.DS_Store`, `Thumbs.db`
  - `local.properties`
  - `*.jks`, `*.keystore*`, `secrets*.json`

# Decision Log
_Last updated: 2026-01-09 • Owner: Team_

Use short entries: **Question • Options • Decision • Rationale • Date • Owner**

- **UI framework?** Compose vs XML → **Compose** for velocity and testability. *(2026-01-05, Desmond)*
- **Location cadence?** 5s vs 10s → **10s** to save battery; 5s min interval. *(2026-01-07, Jackson)*
- **Content format?** Proto vs JSON → **JSON** for readability. *(2026-01-08, Salem)*

