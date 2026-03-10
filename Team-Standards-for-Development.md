# Team Standards for Development
_Last updated: 2026-03-09 • Owner: Salem_

## Communication
- Discord: #treasure-hunt • Standup: async Mon–Fri by 10am
- Meetings: Weekly 30min sync (optional); key notes + decisions captured in Wiki (Decision Log / Release Notes)

## Coding Standards
- Kotlin + Jetpack Compose. Android Studio default formatting; keep composables small and state hoisted when practical.
- Accessibility: prefer semantic labels for key UI elements (headings, buttons, dynamic clue text).
- Package layout: `ui/`, `model/`, `data/` (keep responsibilities clear; avoid circular dependencies).

## Testing
- Unit: basic JUnit tests for small helpers/mappers where applicable.
- UI: Compose UI smoke tests for core screens/flow (objective picker and basic happy path).
- Manual: emulator GPS emulation + offline cache verification + resume check.
- How to run:
  - Unit: `./gradlew testDebugUnitTest`
  - Instrumented/UI: `./gradlew connectedDebugAndroidTest`
- Troubleshooting: Compose BOM versions must remain consistent across `implementation` and `androidTestImplementation` to avoid Gradle resolution errors.

## Branching & Release
- Main/master: protected. Feature branches: `fix/*`, `feat/*`, `docs/*`.
- PRs require 1 reviewer + passing CI.
- Tags: `vX.Y.Z` (optional) -> Play Internal Track (optional).

## Code Review
- Small PRs (<400 lines). PR template includes: What/Why/How Tested/Screenshots.

## CI/CD
- GitHub Actions: assemble, lint, unit tests, and instrumented/UI tests (when configured).
- Release checklist kept in Release Plan & Notes.