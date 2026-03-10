# Security & Privacy (PbD)
_Last updated: 2026-03-09 • Owner: Jackson_

- **Default:** On-device processing; no raw location leaves the device. Hunt content is bundled in-app (assets) and cached locally for offline use.
- **User control:** Just-in-time location permission prompts; user can deny and still use Manual Reveal; app provides a clear path to Settings when needed.
- **Data stored locally:** Only hunt progress state (destination/tier/objective selections) is persisted to support resume; no location history is retained.
- **End-to-end security:** Cached JSON and progress data remain in internal app storage (not shared); future work could add integrity checks for content packs if remote updates are introduced.
- **Transparency:** Document what’s collected (permission only) and how it’s used (proximity tiers + optional Maps deep link); Maps deep link uses system intents / browser and does not upload app data.
- **Positive-sum:** Features (GPS progression, offline-first, resume) are preserved while minimizing data collection and keeping fallbacks available.