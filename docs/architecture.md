# Architecture

Astro Utils is a pure TypeScript library: no runtime network I/O, no process services, and no framework binding. Callers pass a `Date` plus observer latitude/longitude (and optional height or UTC flags where supported); functions return numbers, `Date`s, or small result objects.

## High-level flow

```mermaid
flowchart LR
  subgraph inputs
    D[Date]
    LL[lat / lng]
  end
  subgraph core["src helpers"]
    J[Julian / days]
    SC[sunCoords / moonCoords]
    AA[altitude / azimuth]
  end
  subgraph public["Feature APIs"]
    SP[getSunPosition]
    ST[getSunTimes]
    MP[getMoonPosition]
    MT[getMoonTimes]
    MPH[getMoonPhase]
    CA[getCompassAzimuth]
  end
  D --> J
  LL --> AA
  J --> SC
  SC --> AA
  AA --> SP
  AA --> MP
  J --> ST
  MP --> MT
  SP --> CA
  MP --> CA
```

Julian-day conversion anchors solar and lunar coordinate models. Position APIs combine sidereal time with altitude/azimuth. Rise/set and twilight APIs iterate solar altitude angles (or sample lunar altitude over a day). Compass helpers convert library azimuth into a north-based bearing and an eight-point direction name.

## Repository layout

| Path | Role |
| --- | --- |
| [`src/`](../src/) | All library source (one concern per file in most cases) |
| [`src/index.ts`](../src/index.ts) | Package entry barrel (must export the documented public API) |
| [`src/constants.ts`](../src/constants.ts) | Shared mathematical / Julian constants |
| [`dist/`](../dist/) | Build output (`tsc`); published via `"files": ["dist/**/*"]` |
| [`docs/`](./) | Agent-ready documentation |
| [`roadmap/`](../roadmap/) | Priority todo / completed / cancelled items |
| [`package.json`](../package.json) | Scripts, package metadata, `main` / `types` → `dist` |

There is no application layer, server, or UI package.

## Module groups

**Time and angles**

- `toJulian`, `fromJulian`, `toDays`, `hoursLater`
- `radToDeg`, `normalizeAzimuth`, `azimuthToDirection`
- `DEGREES_TO_RADIANS` and related constants

**Solar chain**

- `solarMeanAnomaly` → `eclipticLongitude` → `sunCoords`
- `getSunPosition` — instantaneous altitude/azimuth
- `getSunTimes` / `getSetJ` — noon, nadir, rise/set, twilight, golden hour, daylight duration

**Lunar chain**

- `moonCoords` → `getMoonPosition` (includes refraction on altitude)
- `getMoonTimes` — samples the day and reports rise/set with compass metadata
- `getMoonPhase` — phase label, illumination percentage, age, next new/full moon fields

**Compass**

- `getCompassAzimuth` — wraps sun or moon position and maps to compass degrees + direction

Assumption: algorithms follow the approaches linked from the README ([Sunrise equation](https://en.wikipedia.org/wiki/Sunrise_equation), [Position of the Moon](https://en.wikipedia.org/wiki/Position_of_the_Moon)), similar in spirit to lightweight JS astronomy ports. Exact numeric tolerance is not specified in the README.

## How a change typically lands

1. Edit or add a focused module under `src/` (prefer extending an existing helper over a large new abstraction).
2. Export anything that is part of the public contract from `src/index.ts`.
3. Run `npm run typecheck`, `npm run lint:check`, and `npm test` (see [development.md](development.md)).
4. Update [api.md](api.md) / README feature bullets if the user-visible surface changed.
5. Move the matching roadmap item in the same change ([contributing.md](contributing.md)).

## Build boundary

`npm run build` cleans `dist/` and compiles with `tsc` (CommonJS, declarations on). Consumers resolve `main` / `types` to `dist/index.js` and `dist/index.d.ts`. An unused `rollup.config.js` may exist in the tree; the supported build path is TypeScript compilation via npm scripts, not Rollup.
