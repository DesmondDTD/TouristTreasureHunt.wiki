# Decision Log
_Last updated: 2026-02-19 • Owner: Team_

Use short entries: **Question • Options • Decision • Rationale • Date • Owner**

- **UI framework?** Compose vs XML -> **Compose** for velocity and testability. *(2026-01-05, Desmond)*
- **Location cadence?** 5s vs 10s -> **10s** to save battery; 5s min interval. *(2026-01-07, Jackson)*
- **Content format?** Proto vs JSON -> **JSON** for readability and easy editing. *(2026-01-08, Salem)*
- **Offline strategy?** Network-only vs cached assets -> **Offline-first cache** seeded from assets with schema-version invalidation. *(2026-02-19, Jackson)*
- **Progress persistence?** None vs Room vs DataStore -> **DataStore** (lightweight local persistence for hunt state). *(2026-02-19, Desmond)*
- **Demo content source?** Hardcoded mock vs JSON file -> **JSON file** as single source of truth for destinations + hints. *(2026-02-19, Team)*
- **Objective filtering?** Ignore objectives vs tag+filter destinations -> **Tag+filter** using JSON `objectives` per destination; if none/all selected include all. *(2026-03-09, Jackson)*
- **First-run UX?** Launch directly into objective picker vs intro screen -> **Intro screen** to reduce awkward start and centralize About + permission entry points. *(2026-03-09, Jackson)*
- **“Location found” moment?** End hunt silently vs reveal screen -> **Destination reveal screen** after tier-3 completion to create a clear success moment. *(2026-03-09, Desmond)*
- **Maps navigation?** None vs deep link -> **Maps deep link** from reveal screen with browser fallback for emulators/no-maps devices. *(2026-03-09, Jackson)*
- **Accessibility & QA?** Manual only vs add automation -> **Font scaling + automated Compose UI tests** to catch regressions and support accessibility requirements. *(2026-03-09, Salem)*