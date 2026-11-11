# Decisions

Lightweight records of choices implied by the README and repository layout. Not a full ADR process — just enough context for agents and humans.

## D1 — Pure calculation library, not an application

**Context:** Callers need sun/moon quantities inside existing JS/TS apps.

**Decision:** Ship a dependency-light TypeScript library of pure functions. No UI, HTTP service, database, or auth.

**Consequences:** Integration is import-and-call. Docs focus on API units and edge cases, not deployment. Roadmap items that invent app infrastructure are out of scope unless explicitly added.

## D2 — TypeScript compiled with `tsc` to CommonJS

**Context:** The package needs typed definitions and a simple publishable `dist/`.

**Decision:** Author in TypeScript (`strict`), build with `tsc`, expose `main` / `types` pointing at `dist/`. Runtime dependencies stay empty; Jest, ESLint, Prettier, and TypeScript are dev-only.

**Consequences:** Consumers get `.d.ts` files. ESM/`exports` map support is a future packaging concern, not current contract. Prefer editing `src/` and rebuilding over hand-editing `dist/`.

## D3 — Feature scope limited to sun, moon, and coordinate helpers

**Context:** The README enumerates solar, lunar, and coordinate capabilities only.

**Decision:** Implement and document those features (positions, rise/set/twilight/golden hour, moon phase/illumination, Julian dates, azimuth → compass). Do not expand to planets, stars, or full ephemerides without a roadmap decision.

**Consequences:** Architecture stays a small acyclic module graph. Accuracy expectations stay “practical app-grade,” aligned with the linked sunrise-equation / lunar-position resources.

## D4 — Observer inputs are civil `Date` plus geographic degrees

**Context:** Applications already work in JS `Date` and lat/lng degrees.

**Decision:** Public calculation entrypoints take `Date` and latitude/longitude in degrees (radians used internally via shared constants). Optional parameters (for example observer height on sun times, `inUTC` on moon times) stay function-specific.

**Consequences:** Callers must understand local vs UTC behaviour for day-bound APIs. Documentation must spell out azimuth conventions and polar/`NaN` edges rather than hiding them behind a framework.

## D5 — Roadmap as three JSON files with stable ids

**Context:** Agents and humans need a shared, importable picture of todo vs done.

**Decision:** Maintain `roadmap/roadmap.json`, `completed.json`, and `cancelled.json` under the `name-roadmap/v1` schema, with permanent kebab-case item ids and moves (never deletes) between files.

**Consequences:** Every meaningful change should update roadmap JSON in the same commit. Format details live in [roadmap-format.md](roadmap-format.md); agent rules in [AGENTS.md](../AGENTS.md).

## D6 — README remains the human entry point

**Context:** Contributors discover the project from the repository root.

**Decision:** Keep [README.md](../README.md) concise (features + resources). Put depth in `docs/` and point agents at `AGENTS.md`.

**Consequences:** Feature lists in the README must stay honest relative to exports and behaviour. Longer guides link from a short Documentation section rather than replacing the README.
