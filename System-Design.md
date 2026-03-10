# System Design
_Last updated: 2026-03-09 • Owner: Team_

## High-level components
- **UI (Compose screens/activities):** Intro (Start/Resume + permissions/About entry), objective selection, clue progression, destination reveal (“Location Found”), finish/about.
- **Data layer:** JSON loader + offline cache, repository mapping JSON DTOs to app models, objective-based filtering.
- **Persistence:** Local storage for hunt progress + selected objectives (resume across restarts).
- **External integration:** Maps deep link from destination reveal screen (geo intent with browser fallback).

## Data flow (offline-first + filtering)
1. App requests destinations via `HuntRepository.loadDestinations()`.
2. Repository loads JSON via `HuntDataStore.loadJson(context)`:
   - returns cached JSON if present and schema matches
   - otherwise copies JSON from `assets/locations_hints.json` into app storage and returns it
3. Repository parses JSON into `LocationHintsFile` and maps it into `Destination + Clue` models (including `objectiveTags` per destination).
4. Objective selection produces a selected objective ID list.
5. Filtering rule:
   - if none selected OR all selected -> include all destinations
   - else -> include destinations where `objectiveTags` intersects selected objectives
6. UI begins hunt using the filtered destination list.
7. Clue progression promotes tiers based on proximity thresholds; Manual Reveal can advance tiers without GPS.
8. When a destination reaches tier 3 completion, the app shows **Destination Reveal** for that destination.
9. Destination Reveal provides:
   - Continue Hunt (advances to next destination by saving progress state)
   - Open in Maps (geo deep link; browser fallback)
10. Progress state is persisted after key transitions (destination/tier/objectives) to support resume.

## Diagram
Intro → Objective Picker → Clue Screen → Destination Reveal → (next Clue / Finish)

Data: assets JSON -> cached JSON -> repository -> Destinations/Clues (with objectiveTags)
Persist: local progress + selected objectives (resume)