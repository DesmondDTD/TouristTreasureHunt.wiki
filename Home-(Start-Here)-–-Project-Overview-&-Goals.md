# Project Overview & Goals
_Last updated: 2026-05-31_

**Tourist’s Treasure Hunt** is an Android (Jetpack Compose) app that helps travelers explore the Oregon Coast through a “treasure hunt” experience. Users select travel objectives and receive tiered clues that reveal a destination as they get closer (GPS-based), with a manual reveal fallback for demos/testing. The MVP uses a JSON content pack as the source of truth for destinations and supports offline-first behavior and resuming progress between app sessions.

## Demo success checklist (MVP)
- [x] Intro screen provides clean entry point (Start/Resume indicator) and centralizes About + location permission entry
- [x] User can select objectives and start a hunt
- [x] Destinations are filtered based on selected objectives (none/all = include all)
- [x] App loads real hunt locations + clues from `locations_hints.json` (with coordinates + objective tags)
- [x] Clue progression (tier gating) works (GPS or manual reveal)
- [x] Location Found screen appears after tier-3 completion for each destination
- [x] Maps deep link available from Location Found screen (browser fallback for emulator/no-maps environments)
- [x] Offline-first: app still works without network (cached hunt JSON)
- [x] Progress persistence: leaving/reopening resumes hunt state (including selected objectives)
- [x] Accessibility improvements started (text scaling/contrast validation) + automated Compose UI test coverage added
- [x] Expanded content pack: added 15 new destinations to `locations_hints.json` (coordinates, tagged objectives, 3-tier hints).
- [x] GPS proximity updates verified in emulator using high-accuracy location updates
- [x] Manual Reveal remains as the user-facing fallback... removed developer-style Simulate Move Closer button from final UI
- [x] Final testing completed: manual accessibility checks, Android device testing, and Compose UI smoke tests