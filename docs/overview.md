# Overview

**Astro Utils** (`astro-utils`) is a lightweight astronomy calculation library for JavaScript and TypeScript applications. It focuses on practical solar and lunar quantities: positions, rise/set (and twilight) times, moon phase and illumination, plus a few coordinate helpers such as Julian dates and compass directions from azimuth.

## Who it is for

- App and site developers who need sun/moon times or sky angles without pulling in a heavy astronomy stack
- TypeScript projects that want typed helpers around dates, latitude, and longitude
- Agents and contributors working in this repository (see [AGENTS.md](../AGENTS.md))

## Core capabilities

As described in the [README](../README.md):

| Area | Capabilities |
| --- | --- |
| Solar | Sun altitude/azimuth; sunrise/sunset; civil, nautical, and astronomical twilight; golden hour; solar noon and nadir; daylight duration |
| Lunar | Moon altitude, azimuth, and distance; moonrise/moonset with compass directions; moon phase; illumination percentage |
| Coordinates | Julian date conversions; azimuth → compass direction |

Implementation lives under [`src/`](../src/), with composition from small pure helpers (Julian day, solar/lunar coordinates, altitude/azimuth) into higher-level functions such as `getSunTimes` and `getMoonTimes`.

## Non-goals

Assumption (not contradicted by the README): this library is **not** aiming to be a full ephemeris, planetarium, or high-precision navigation system. It does not provide:

- Planetary or satellite ephemerides beyond the sun and moon features listed above
- A UI, HTTP API, database, or authentication layer
- Guaranteed arc-second accuracy or formal IAU standards compliance (algorithms follow common sunrise-equation / lunar-position approaches; see README resources)

## Status

Project status is **active** (v0.1.0). The feature set in the README is implemented in source; packaging and public exports still need hardening — see [roadmap/roadmap.json](../roadmap/roadmap.json).

## Next reads

- [Getting started](getting-started.md) — install, build, first useful call
- [Architecture](architecture.md) — modules and data flow
- [API outline](api.md) — intended public surface and conventions
- [Development](development.md) — scripts and local workflow
