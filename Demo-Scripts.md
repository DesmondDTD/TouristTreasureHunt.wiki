# Demo Scripts
_Last updated: 2026-03-09 • Owner: Team_

## MVP Demo (5 min)
1. Launch -> show **Intro screen** (Resume indicator if applicable).
2. Tap **Start Hunt** -> objective picker appears.
3. Select **Scenic** (or any single objective) -> Start Hunt -> verify destinations are filtered.
4. Show clue tier 1 + distance (GPS or emulator location).
5. Use **Simulate Move Closer** (or GPS) to progress to tier 2 -> tier 3.
6. After tier 3, **Destination Reveal (“Location Found”)** screen appears.
7. Tap **Open in Maps** (geo intent; browser fallback works on emulator).
8. Tap **Continue Hunt** (advances to next destination) or finish hunt if last destination.
9. Optional: show **Manual Reveal** fallback still works without GPS.

## Offline check (30 sec)
- Turn off network -> relaunch -> hunt still loads (cached JSON).

## Resume check (30 sec)
- Start a hunt -> force close app -> relaunch -> app resumes where you left off.