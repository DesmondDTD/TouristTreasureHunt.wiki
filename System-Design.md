# System Design
_Last updated: 2026-01-09 • Owner: Jackson_

## Architecture
- Android app (Compose, Kotlin, Navigation).
- Domain use-cases: buildHunt(), gateByProximity(), persistProgress().
- Data: local JSON pack + DataStore/Room cache (offline useage); optional remote refresh.

**Component Diagram (text)**  
UI (Compose screens) ⇄ Domain (use-cases) ⇄ Data (cache + loader)  
Location: FusedLocationProvider (balanced accuracy, 10sec cadence)

## Data Model
- `Objective(id, label)`  
- `Clue(tier, text, proximityMeters)`  
- `Destination(name, lat, lon, clues[])`  
- `Hunt(objectives[], destinations[])`

## Traceability sketch
Findings → (User stories + Risks + NFRs) → MVP scope ↔ Metrics.  
