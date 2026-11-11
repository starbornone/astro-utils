# Roadmap format contract

This repository keeps product/engineering status in three JSON files under [`roadmap/`](../roadmap/). Other repos and tools may import the same shape (`name-roadmap/v1`). Coding agents must follow these rules when moving work.

## Files

| File | `file` field | Role |
| --- | --- | --- |
| [`roadmap/roadmap.json`](../roadmap/roadmap.json) | `"roadmap"` | Project status + todo items, **highest priority first** |
| [`roadmap/completed.json`](../roadmap/completed.json) | `"completed"` | Finished items |
| [`roadmap/cancelled.json`](../roadmap/cancelled.json) | `"cancelled"` | Explicitly abandoned items |

## Schema

All three files share this structure:

```json
{
  "schema": "name-roadmap/v1",
  "file": "roadmap",
  "updatedAt": "2026-11-11T22:59:00+11:00",
  "project": {
    "key": "astro-utils",
    "title": "Astro Utils",
    "status": "active",
    "summary": "Optional; only in roadmap.json."
  },
  "items": [
    {
      "id": "stable-kebab-id",
      "title": "Short imperative title",
      "group": "Optional area",
      "notes": "Optional detail"
    }
  ]
}
```

### Field rules

1. `schema` is always `"name-roadmap/v1"`. `file` is `"roadmap"`, `"completed"`, or `"cancelled"` to match the filename.
2. `project.key`, `project.title`, and `project.status` are **identical** in all three files. Never change `project.key`. `status` is `active`, `paused`, or `complete`. `summary` appears **only** in `roadmap.json`.
3. Every item has an `id`: lowercase kebab-case, unique across all three files, **never renamed and never reused**, even after completion or cancellation. Titles and notes may be edited; the id stays the same.
4. Allowed item fields: `id`, `title`, `group`, `notes`, plus:
   - `completedAt` (required in `completed.json` only)
   - `cancelledAt` and optional `reason` (`cancelled.json` only)
   Add no other fields.
5. When work finishes, **move** the item from `roadmap.json` to the **end** of `completed.json` and add `completedAt`. When dropped, move to the end of `cancelled.json` with `cancelledAt` and a short `reason`. Never delete an item outright. To revive a cancelled item, move it back to `roadmap.json` with the same id and remove `cancelledAt` / `reason`.
6. Each item is in exactly one file. Split work into new items with new ids rather than changing what an existing id means.
7. Set `updatedAt` in every file you change. Timestamps are ISO 8601 **with a UTC offset** (for example `2026-11-11T22:59:00+11:00`).
8. Keep `roadmap.json` items in priority order. Titles ≤ 500 characters; notes and reasons ≤ 20,000; ≤ 2,000 items per file.
9. Valid JSON only: UTF-8, two-space indent, no comments, no trailing commas. A missing file should be created with `"items": []`.
10. Update the roadmap in the **same change** as the work it describes. Mark completed only when that work is actually done.

## Move semantics

```text
roadmap.json  --(done)-->  completed.json   (+ completedAt)
roadmap.json  --(drop)-->  cancelled.json   (+ cancelledAt, optional reason)
cancelled.json --(revive)--> roadmap.json   (strip cancelledAt / reason; same id)
```

## Minimal valid examples

### `roadmap/roadmap.json`

```json
{
  "schema": "name-roadmap/v1",
  "file": "roadmap",
  "updatedAt": "2026-11-11T22:59:00+11:00",
  "project": {
    "key": "astro-utils",
    "title": "Astro Utils",
    "status": "active",
    "summary": "Lightweight TypeScript library for sun and moon calculations."
  },
  "items": [
    {
      "id": "export-public-api",
      "title": "Export documented astronomy APIs from src/index.ts",
      "group": "packaging",
      "notes": "Barrel currently re-exports only a subset of helpers."
    }
  ]
}
```

### `roadmap/completed.json`

```json
{
  "schema": "name-roadmap/v1",
  "file": "completed",
  "updatedAt": "2026-11-11T22:59:00+11:00",
  "project": {
    "key": "astro-utils",
    "title": "Astro Utils",
    "status": "active"
  },
  "items": [
    {
      "id": "solar-times-api",
      "title": "Implement sunrise, twilight, golden hour, and daylight duration",
      "group": "solar",
      "notes": "Shipped per README solar feature list.",
      "completedAt": "2026-11-11T22:59:00+11:00"
    }
  ]
}
```

### `roadmap/cancelled.json`

```json
{
  "schema": "name-roadmap/v1",
  "file": "cancelled",
  "updatedAt": "2026-11-11T22:59:00+11:00",
  "project": {
    "key": "astro-utils",
    "title": "Astro Utils",
    "status": "active"
  },
  "items": []
}
```

## Project identity for this repo

- **key:** `astro-utils` (stable forever)
- **title:** `Astro Utils`
- **status:** `active` (change only when the project truly pauses or completes)

See also [AGENTS.md](../AGENTS.md) and [contributing.md](contributing.md).
