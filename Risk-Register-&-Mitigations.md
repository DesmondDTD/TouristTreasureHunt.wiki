# Risk Register & Mitigations
_Last updated: 2026-03-09 • Owner: Salem_

| ID | Risk | Prob | Impact | Mitigation |
|---|---|---|---|---|
| R1 | GPS inaccurate/unavailable | M | H | Manual reveal fallback; clear UX messaging; test on device + emulator; use coarser thresholds if needed |
| R2 | Stale/low-quality content | M | H | Keep `locations_hints.json` as source of truth; schema/versioning; periodic content review; add objective tags validation checklist |
| R3 | Battery drain | M | M | Balanced location priority; 10s cadence; stop updates when off-screen |
| R4 | Privacy concerns | L | H | On-device default; no raw location upload; just-in-time permission prompts; clear rationale + settings access |
| R5 | Objective filtering/data mismatch | M | M | Validate JSON `objectives` tags against supported objective IDs; default behavior none/all = include all; add UI test for filtering |
| R6 | Maps deep link inconsistencies (emulator/no Maps app) | M | L | Use browser fallback for Google Maps URL; test on physical device; document emulator limitations in Dev Setup |
| R7 | Regression risk as features grow | M | M | Maintain automated Compose UI smoke tests; run `connectedDebugAndroidTest` in CI/PRs |