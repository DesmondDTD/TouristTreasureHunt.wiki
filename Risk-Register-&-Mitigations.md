# Risk Register & Mitigations
_Last updated: 2026-01-09 • Owner: Salem_

| ID | Risk | Prob | Impact | Mitigation |
|---|---|---|---|---|
| R1 | GPS inaccurate/unavailable | M | H | Manual reveal; coarser thresholds; clear UI |
| R2 | Stale/low-quality content | M | H | Location queue; schema checks; updatedAt |
| R3 | Battery drain | M | M | Balanced priority; 10s cadence; stop updates off-screen |
| R4 | Privacy concerns | L | H | On-device default; no raw coords upload; clear consent |
