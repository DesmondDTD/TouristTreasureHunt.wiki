# Handoff, Reflection, and Future Work
_Last updated: 2026-02-19 • Owner: Team_

## Limits of current build
- One region (Oregon Coast) with a small curated set of locations/hints.
- Tier logic is fixed to 3 tiers and proximity categories (far/near/very_near).
- GPS behavior can vary by emulator/device; manual reveal remains the fallback.
- Accessibility validation is in-progress (contrast/font scaling/tap targets need a full sweep).

## If we had two more weeks
- Expand destinations and refine clue writing + “found location” experience.
- Add clearer onboarding/intro and stronger location-permission guidance.
- Complete accessibility QA (TalkBack sweep, contrast checks, larger type verification).
- Optional admin workflow for submissions + review queue (post-MVP).

## Tips for the next team
- Treat `locations_hints.json` as the single source of truth.
- Bump `SCHEMA_VERSION` when JSON changes to avoid stale cached content.
- Keep manual reveal as a permanent fallback for demos and accessibility.