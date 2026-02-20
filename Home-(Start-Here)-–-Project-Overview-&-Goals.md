# Project Overview & Goals
_Last updated: 2026-02-19 • Owner: Team_

**Tourist’s Treasure Hunt** is an Android (Jetpack Compose) app that helps travelers explore the Oregon Coast through a “treasure hunt” experience. Users select travel objectives and receive tiered clues that reveal a destination as they get closer (GPS-based), with a manual reveal fallback for demos/testing.

## Demo success checklist (MVP)
- [x] User can select objectives and start a hunt
- [x] App loads real hunt locations + clues from `locations_hints.json`
- [x] Clue progression (tier gating) works (GPS or manual reveal)
- [x] Offline-first: app still works without network (cached hunt JSON)
- [x] Progress persistence: leaving/reopening resumes hunt state (DataStore)
- [ ] (Optional) Destination “Found” UX polish (confetti, share, etc.)