# Data Model & Schemas
_Last updated: 2026-04-30 • Owner: Salem_

## Content JSON schema (assets/locations_hints.json)
Top-level fields:
- `version` (int) — schema/content version (used to invalidate cache)
- `region` (string)
- `items` (array)

Each item:
- `slug` (string, unique)
- `displayName` (string)
- `lat` (double)
- `lng` (double)
- `objectives` (array of strings) — objective tags used for filtering (e.g., `["scenic"]`)
- `hints` (array)

Each hint:
- `tier` (int: 1..3)
- `proximity` (string enum: `far | near | very_near`)
- `text` (string)

## Validator checklist (manual or future CI)
- Tiers are contiguous (1,2,3) for each destination.
- Proximity values are valid enum.
- Hint order is tier-ascending (or the loader sorts by tier).
- Coords are valid:
  - lat: [-90, 90]
  - lng: [-180, 180]
- `slug` is unique across items.
- Each destination has at least 1 objective tag.
- Objective tags are valid IDs from the app objective list (e.g., `scenic | history | adventure`).
- Each destination includes `objectives` tags and a complete 3-tier hint chain.
- Coordinates are now required (no `null` for lat or lng).
- Total destinations currently in our JSON: 18.

## Persistence schema (DataStore)
Stored locally (on-device):
- active hunt destinations + current indices (e.g., `destIdx`, `tier`)
- selected objectives (ids)
- optional: last started timestamp / last updated timestamp

> Note: No server sync in MVP; all storage is local.