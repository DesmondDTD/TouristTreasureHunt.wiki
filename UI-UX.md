# UI/UX
_Last updated: 2026-05-31_

- Screens: **Intro** (Start/Resume + About + permission entry), objective picker, clue progression (tiered hints), **Location Found** (destination reveal + Open in Maps), finish/share.
- Objective filtering: selecting a subset of objectives filters which destinations appear in the hunt (none/all = include all).
- Accessibility: scalable type (font scaling validation), meaningful labels/semantics for key UI text/buttons, touch targets greater than or equal to 48dp.
- Outdoor use: minimal text blocks, high contrast, avoid glare-heavy color combos; ensure “primary action” buttons remain visible at larger font sizes.
- Testing support: core UI smoke tests exist for the objective picker / happy path to catch basic regressions.
- Clue screen now focuses on the real user flow: GPS-based progression plus Manual Reveal fallback. Developer/demo-only Simulate Move Closer control was removed for final polish.