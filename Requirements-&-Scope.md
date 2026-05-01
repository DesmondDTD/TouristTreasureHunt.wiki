# Requirements & Scope
_Last updated: 2026-04-30 • Owner: Team_

## Key features
- Intro screen provides a clean entry point and centralizes About + location permission entry.
- Objective selection generates a hunt.
- **Objective filtering:** if none/all objectives are selected, include all destinations; if a subset is selected, include destinations matching at least one selected objective tag.
- Tiered clue progression: clues become more specific as proximity increases.
- Manual reveal fallback for demos/accessibility/testing.
- **Static content pipeline:** destinations + clues are sourced from `assets/locations_hints.json` (coordinates + objective tags).
- **Offline-first:** JSON is cached locally on first run and reused (schema-versioned).
- **Progress persistence:** hunt state is stored locally so the user can resume (includes selected objectives).
- **Location Found screen:** shown after tier-3 completion for each destination, with an **Open in Maps** deep link (browser fallback on emulator/no-maps).
- Content scale: destinations lie within JSON and can be expanded without code changes; each destination includes objective tags, lat and long coordinates, and 3-tier hints.

## Metrics
- App can launch and start a hunt in < 5 seconds on emulator/device.
- Offline mode: hunt still starts and clue screen loads with no connectivity.
- Data integrity: JSON parsing errors do not crash the app.
- Accessibility: core screens remain usable with increased font size (no clipping).
- Quality: core UI smoke test(s) run via `connectedDebugAndroidTest` without regressions.