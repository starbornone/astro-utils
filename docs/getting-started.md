# Getting started

Get a local copy of Astro Utils building, then make one useful astronomy call.

## Prerequisites

- **Node.js** and **npm** (Node 18+ recommended; the repo does not declare an `engines` field — assumption)
- Git, to clone the repository
- A TypeScript-aware editor is optional but helpful

If `node` or `npm` is missing, install a current LTS Node distribution and reopen the terminal before continuing.

## Install

From the repository root:

```bash
npm install
```

`prepare` runs after install and attempts `husky install` plus `npm run build`. If Husky hooks are not present in the clone, you may see a Husky-related warning or failure; you can still build explicitly:

```bash
npm run build
```

Success: `dist/` contains compiled `.js` and `.d.ts` files, including `dist/index.js`.

## Verify

```bash
npm run typecheck
npm run lint:check
npm test
```

- Typecheck should exit 0 with no emit.
- Lint should report no errors on `src/**/*.ts`.
- Tests use Jest. The suite may currently pass with **no test files** because scripts allow `--passWithNoTests`. Treat a green empty suite as “tooling works,” not “astronomy behaviour is verified.”

Full local gate (same idea as `npm run ci`):

```bash
npm run ci
```

## First useful action

Assumption: until the package barrel exports the full feature surface, import from source modules while developing inside this repo (or deep-import after build). Prefer fixing exports if you are packaging for others — see roadmap item `export-public-api`.

Example using sun times for an observer (Sydney-ish coordinates):

```ts
import { getSunTimes } from './src/getSunTimes';

const times = getSunTimes(new Date(), -33.8688, 151.2093);
console.log(times.sunrise, times.sunset, times.daylightHours);
```

Or moon position:

```ts
import { getMoonPosition } from './src/getMoonPosition';

const moon = getMoonPosition(new Date(), -33.8688, 151.2093);
console.log(moon.altitude, moon.azimuth, moon.distance);
```

Confirm values look sane for the date and location (sunrise before sunset at mid-latitudes; moon distance on the order of hundreds of thousands of kilometres).

## Failure symptoms

| Symptom | Likely cause | What to try |
| --- | --- | --- |
| `npm install` fails on `husky install` | Hooks directory missing / prepare script | Run `npm run build` directly; fix or relax `prepare` later |
| `Cannot find module 'dist/...'` | Build not run | `npm run build` |
| Imports of `getSunTimes` from package root fail | Incomplete `src/index.ts` barrel | Import the module path, or complete public exports |
| `Invalid Date` / `NaN` in sun times | Polar day/night or bad lat/lng/height | Check coordinates; see [api.md](api.md) edge notes |
| Empty Jest run still exits 0 | `--passWithNoTests` | Do not assume coverage; add tests under `__tests__/` |

## Platforms

Developed as a standard Node/npm TypeScript package. Browser bundlers can consume built JS if they support CommonJS or rebundle `src/`. The README does not claim specific browser polyfills; `Date` and `Math` are the only runtime assumptions.

## Next

- [API outline](api.md)
- [Development](development.md)
- [Architecture](architecture.md)
