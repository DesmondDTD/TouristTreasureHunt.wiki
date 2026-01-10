# Team Standards for Development
_Last updated: 2026-01-09 • Owner: Salem_

## Communication
- Discord: #treasure-hunt • Standup: async Mon–Fri by 10am
- Meetings: Weekly 30min sync; notes to Wiki → Release Notes page

## Coding Standards
- Kotlin + Jetpack Compose. ktlint/Spotless + Android Studio default formatting (for simplicity).
- Compose: preview functions for screens, M3 components, and state hoisted.
- Package layout: `model/`, `ui/`, `data/`, and `domain/`.

## Testing
- Unit: JUnit/Truth for domain + data mappers.
- UI: Compose UI tests for both the nav and clue tiered progression.
- Manual: emulator GPS script (WIP) + demo scripts (see Demo Scripts page).
- How to run: `./gradlew testDebugUnitTest connectedDebugAndroidTest`

## Branching & Release
- Main: protected. Feature branches: `fix/*`, `feat/*`, `docs/*`.
- PRs require 1 reviewer + passing CI.
- Tags: `vX.Y.Z` → Play Internal Track.

## Code Review
- Small PRs (<400 lines). Template includes: “What/Why/How Tested/Screenshots”.

## CI/CD
- GitHub Actions: assemble, lint, unit/UI tests. Artifacts uploaded to Actions.
- Release checklist in the Release Plan page.
