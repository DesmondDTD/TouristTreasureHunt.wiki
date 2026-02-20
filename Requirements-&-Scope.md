# Requirements & Scope
_Last updated: 2026-02-19 • Owner: Team_

## Key features (condensed)
- Objective selection → generates a hunt.
- Tiered clue progression: clues become more specific as proximity increases.
- Manual reveal fallback for demos/accessibility/testing.
- **Static content pipeline:** destinations + clues are sourced from `assets/locations_hints.json`.
- **Offline-first:** JSON is cached locally on first run and reused (schema-versioned).
- **Progress persistence:** current hunt state is stored locally (DataStore) so the user can resume.

## Metrics (initial)
- App can launch and start a hunt in < 5 seconds on emulator/device.
- Offline mode: hunt still starts and clue screen loads with no connectivity.
- Data integrity: JSON parsing errors do not crash the app (fails gracefully).