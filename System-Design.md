# System Design
_Last updated: 2026-02-19 • Owner: Team_

## High-level components
- **UI (Compose screens):** objective selection, clue progression, destination reveal, about.
- **Data layer:** JSON loader + offline cache, repository mapping to app models.
- **Persistence:** DataStore to save/resume active hunt progress.

## Data flow (offline-first)
1. App requests destinations via `HuntRepository.loadDestinations()`
2. Repository loads JSON via `HuntDataStore.loadJson(context)`
3. DataStore:
   - returns cached JSON if present and schema matches
   - otherwise copies JSON from `assets/locations_hints.json` into app storage and returns it
4. Repository parses JSON into `LocationHintsFile` and maps it into `Destination + Clue` models
5. UI displays destinations/clues and drives progression
6. Progress state is written to DataStore after changes (tier/destination index/etc.)
