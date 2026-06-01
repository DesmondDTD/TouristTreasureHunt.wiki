# Release Plan & Notes
_Last updated: 2026-05-31_

## Milestone M1 (Prototype)
- Objective selector, clue screen, manual reveal, finish and share.
- Known issues: emulator GPS inconsistencies; limited content set.

## Milestone M2 (MVP)
- JSON-backed curated content pack v1 (assets) with coordinates + objective tags.
- Objective-based filtering (none/all = include all; subset = filter destinations).
- Offline-first cache (seed from assets, schema-version invalidation).
- Progress persistence (resume hunt after restart; includes selected objectives).
- Intro screen + cleaner entry flow (About + permission entry points centralized).
- Location Found screen after tier-3 completion + Maps deep link (browser fallback on emulator/no-maps).
- Accessibility improvements (text scaling/contrast validation) + automated Compose UI test coverage.
- Internal Play track build (optional).

## Release Notes (rolling)
- **v0.6.0** - Verified emulator GPS proximity updates, removed Simulate Move Closer from final UI, and completed final testing/documentation pass.
- **v0.5.0** - Added 15 new Oregon Coast destinations to the JSON content pack.
- **v0.4.0** - Intro screen, objective filtering, Location Found screen, Maps deep link + browser fallback, accessibility improvements + Compose UI tests.
- **v0.3.0** - JSON is source of truth; offline cache + progress persistence.
- **v0.2.0** - Activity Result API for permissions; distance auto-promotion.
- **v0.1.0** - First playable demo.