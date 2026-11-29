# AGENTS

Guidance for coding agents working in this repository.

## Project

- **Title:** Astro Utils
- **Key:** `astro-utils`
- **Purpose:** Lightweight astronomy calculation library for JavaScript/TypeScript applications. It provides utilities for sun and moon positions, phases, rise/set (and twilight) times, Julian date helpers, and azimuth-to-compass conversion — without a UI, server, or database.

## Layout

| Path | Why it matters |
| --- | --- |
| [README.md](README.md) | Human entry point and authoritative feature list |
| [src/](src/) | Library source; one concern per file in most cases |
| [src/index.ts](src/index.ts) | Package barrel — public exports must live here |
| [docs/](docs/) | Overview, architecture, getting started, development, API outline |
| [docs/roadmap-format.md](docs/roadmap-format.md) | Roadmap JSON contract |
| [roadmap/](roadmap/) | `roadmap.json` / `completed.json` / `cancelled.json` |
| [package.json](package.json) | Scripts and package metadata (`main`/`types` → `dist/`) |
| `dist/` | Generated build output — do not hand-edit |

## Working agreements

Use the scripts that already exist; do not invent new stacks.

```bash
npm install
npm run build
npm run typecheck
npm run lint:check
npm run format:check
npm test
npm run ci
```

- Prefer `lint:check` over `lint` unless you intentionally want ESLint `--fix`.
- Jest matches `**/__tests__/**/*.test.ts`. An empty suite may still pass today because of `--passWithNoTests` — do not treat that as proof of correctness.
- There is no GitHub Actions workflow in-repo; `npm run ci` is the local gate.
- Keep runtime dependencies empty unless a roadmap item says otherwise.

## Documentation

- Update [docs/](docs/) when behaviour, setup, architecture, or public API contracts change.
- Keep [README.md](README.md) feature bullets honest relative to exports and behaviour.
- Prefer linking to docs over duplicating long guides in the README.
- Start from [docs/overview.md](docs/overview.md); API units and edges are in [docs/api.md](docs/api.md).

## Roadmap

This project's key is `astro-utils` and its title is `Astro Utils`. Keep the
roadmap in three files in `roadmap/` at the repository root:

- `roadmap/roadmap.json`: project status and items still to do, highest priority first
- `roadmap/completed.json`: finished items
- `roadmap/cancelled.json`: items that will not be done

All three use this shape:

```json
{
  "schema": "name-roadmap/v1",
  "file": "roadmap",
  "updatedAt": "2026-10-14T09:30:00+11:00",
  "project": { "key": "astro-utils", "title": "Astro Utils", "status": "active", "summary": "Optional, roadmap.json only." },
  "items": [
    { "id": "stable-kebab-id", "title": "Short imperative title", "group": "Optional area", "notes": "Optional detail" }
  ]
}
```

Rules:

1. `schema` is always `"name-roadmap/v1"`. `file` is `"roadmap"`,
   `"completed"` or `"cancelled"` to match the filename.
2. `project.key`, `project.title` and `project.status` are identical in all
   three files. Never change `project.key`. `status` is `active`, `paused` or
   `complete`. `summary` appears only in `roadmap.json`.
3. Every item has an `id`: lowercase kebab-case, unique across all three files,
   never renamed and never reused, even after the item is completed or cancelled.
   Titles and notes may be edited freely; the id stays the same.
4. Allowed item fields are `id`, `title`, `group` and `notes`, plus
   `completedAt` (`completed.json` only, required) and `cancelledAt` with an
   optional `reason` (`cancelled.json` only). Add no other fields.
5. When work is finished, move the item from `roadmap.json` to the end of
   `completed.json` and add `completedAt`. When it is dropped, move it to the
   end of `cancelled.json` and add `cancelledAt` and a short `reason`. Never
   delete an item outright. If a cancelled item is revived, move it back to
   `roadmap.json` with the same id and remove `cancelledAt`/`reason`.
6. Each item is in exactly one file. Split work into new items with new ids
   rather than changing what an existing id means.
7. Set `updatedAt` in every file you change. Timestamps are ISO 8601 with a
   UTC offset, e.g. `2026-10-14T09:30:00+11:00`.
8. Keep `roadmap.json` items in priority order. Titles are at most 500
   characters; notes and reasons at most 20,000; at most 2,000 items per file.
9. Output valid JSON only: UTF-8, two-space indent, no comments, no trailing
   commas. Create a missing file with an empty `items` array.
10. Update the roadmap in the same change as the work it describes: mark an
    item completed only when that work is actually done.

The format contract for other repositories this repo will import is in
[docs/roadmap-format.md](docs/roadmap-format.md).

## Do / don’t

**Do**

- Prefer small, reviewable diffs in the relevant `src/` module
- Update roadmap JSON in the same change as the work
- Re-export new public APIs from `src/index.ts`
- Add behavioural tests for astronomy results you change
- Document units, azimuth conventions, and edge cases

**Don’t**

- Rename or reuse roadmap item ids
- Invent APIs, celestial bodies, auth, databases, or CI systems the project does not use
- Hand-edit `dist/`
- Mark roadmap items completed before the work lands
- Expand scope past the README feature list without a new roadmap item

## GitHub Actions

- Run routine lint, type checks, tests, and builds locally using this repository's documented commands. Verify docs-only changes locally.
- Reserve GitHub Actions for critical jobs such as required merge checks, security checks that protect production, releases, production deployments, and backups. Before adding or expanding a workflow, document what it protects and why local verification or an existing job is insufficient.
- Keep critical workflows lean. Use one automatic trigger per purpose where possible, cancel superseded check runs, and skip irrelevant changes where compatible with required checks. Use manual dispatch for occasional jobs that need a hosted runner. Rerun a failed job only after addressing the failure or identifying it as transient.
- Keep required checks and production safeguards in place. Before changing their triggers or removing a job, check branch protection, deployment dependencies, and required status check names.
