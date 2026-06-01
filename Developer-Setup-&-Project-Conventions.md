# Developer Setup & Project Conventions
_Last updated: 2026-05-31_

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

## Objective filtering
- Destinations in `locations_hints.json` include an `objectives` field (e.g., `["scenic"]`).
- If none or all objectives are selected, the hunt includes all destinations.
- If a subset is selected, only destinations matching at least one selected objective tag are included.

## Test
- **Unit tests:** `./gradlew testDebugUnitTest`
- **UI tests (instrumented):** `./gradlew connectedDebugAndroidTest`
- **CI:** GitHub Actions runs assemble, lint, unit/UI tests on pull requests.

## GPS Emulation
- Emulator → Extended Controls → Location: set latitude/longitude near a destination to test proximity promotion.
- GPS proximity testing now works best with high-accuracy location updates.
- Wait a few seconds after setting emulator coordinates for the distance and tier to update.
- Tip: start far (> 3000 m), then step closer (≈1000 m → ≈250 m) to trigger tier promotion.

## Maps deep link testing
- The Location Found screen includes an **Open in Maps** button.
- On emulators without Google Maps installed, the app falls back to opening the location in a browser.
- For full Maps-app testing, use an AVD with Google Play and install Google Maps (or test on a physical device).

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

### UI test notes (Compose)
- Compose UI tests run from `app/src/androidTest/...` using `./gradlew connectedDebugAndroidTest`.
- If Gradle fails with Compose BOM version conflicts, ensure the androidTest Compose BOM matches the project’s Compose BOM.

## Final testing notes
- Manual accessibility testing: font scaling, contrast, and button visibility on core screens.
- Device testing: Android phone validation for Maps, offline cache, permissions, and resume behavior.
- Manual functional testing: objective filtering, reveal flow, and hunt finalization.
- Automated testing: Compose UI smoke tests for core UI behavior.

## Content sanity check
- Verify app loads all destinations from JSON (Start Hunt button is enabled).
- Test objective filtering by selecting one objective and confirming only the matching destinations appear.
- If content changes do not appear, uninstall and reinstall to clear cached JSON.