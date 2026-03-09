# Handoff, Reflection, and Future Work
_Last updated: 2026-03-09 • Owner: Team_

## Limits of current build
- One region (Oregon Coast) with a small curated set of locations/hints.
- Tier logic is fixed to 3 tiers and proximity categories (far/near/very_near).
- GPS behavior can vary by emulator/device; manual reveal remains the fallback.
- Objective filtering is implemented, but content coverage is still small (3 destinations).
- Accessibility improvements (font scaling + contrast adjustments) are started, but a full TalkBack and contrast audit is still pending.

## If we had two more weeks
- Expand destination set and continue refining clue writing for consistency and tone.
- Polish the “Location Found” experience (animation timing, copy, optional links per destination).
- Finish accessibility QA: TalkBack sweep, contrast validation.
- Strengthen automated tests (add tests for reveal screen + objective filtering edge cases).
- Optional admin workflow for submissions + review queue (post-MVP).

## Tips for the next team
- Treat `locations_hints.json` as the single source of truth; keep objective tags consistent with the app’s objective IDs.
- Bump `SCHEMA_VERSION` when JSON schema/content changes to avoid stale cached content during development/testing.
- Keep manual reveal as a permanent fallback for demos and accessibility.
- Prefer testing Maps deep links on a physical device or an emulator with Google Play + Maps installed; browser fallback exists for other environments.