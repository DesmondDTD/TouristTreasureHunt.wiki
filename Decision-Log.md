# Decision Log
_Last updated: 2026-02-19 • Owner: Team_

Use short entries: **Question • Options • Decision • Rationale • Date • Owner**

- **UI framework?** Compose vs XML -> **Compose** for velocity and testability. *(2026-01-05, Desmond)*
- **Location cadence?** 5s vs 10s -> **10s** to save battery; 5s min interval. *(2026-01-07, Jackson)*
- **Content format?** Proto vs JSON -> **JSON** for readability and easy editing. *(2026-01-08, Salem)*
- **Offline strategy?** Network-only vs cached assets -> **Offline-first cache** seeded from assets with schema-version invalidation. *(2026-02-19, Jackson)*
- **Progress persistence?** None vs Room vs DataStore -> **DataStore** (lightweight local persistence for hunt state). *(2026-02-19, Desmond)*
- **Demo content source?** Hardcoded mock vs JSON file -> **JSON file** as single source of truth for destinations + hints. *(2026-02-19, Team)*