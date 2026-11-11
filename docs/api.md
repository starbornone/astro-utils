# API outline

Intended public surface for Astro Utils, aligned with the [README](../README.md) feature list and modules under [`src/`](../src/).

**Assumption:** These functions are the library’s product API even when the package barrel (`src/index.ts`) does not yet re-export all of them. Until `export-public-api` is done, import from the module path while developing in-repo.

## Conventions

| Topic | Behaviour |
| --- | --- |
| Coordinates | Latitude and longitude in **degrees** |
| Time | JavaScript `Date` (UTC instant); some day-window APIs also interpret the calendar day in local or UTC |
| Internal trig | Radians; `DEGREES_TO_RADIANS` in `constants.ts` |
| Sun/moon position azimuth | Library azimuth is **south-based** (SunCalc-style): 0 toward south, positive toward west. Compass helpers add 180° and normalize for a **north-based** bearing |
| Altitude | Radians. Moon position applies atmospheric refraction; sun position currently does not — treat as a known inconsistency until unified |
| Return dates | Civil `Date` instants derived from Julian days |

## Solar

### `getSunPosition(date, lat, lng)`

Returns `{ azimuth, altitude }` in radians for the sun at the given instant and observer location.

### `getSunTimes(date, lat, lng, height?)`

Returns a `SunData` object including:

- `solarNoon`, `nadir`
- `sunrise`, `sunset`, `sunriseEnd`, `sunsetStart`
- `dawn`, `dusk` (civil)
- `nauticalDawn`, `nauticalDusk`
- `nightEnd`, `night` (astronomical)
- `goldenHourEnd`, `goldenHour`
- `daylightHours` — human-readable duration string

`height` is observer elevation in metres (default `0`), used for a simple horizon correction.

**Edges:** At polar day/night (or extreme twilight angles), hour-angle math may yield `NaN` and invalid dates. Negative `height` is invalid input. Validate coordinates before relying on results.

Helper: `getSetJ(...)` — Julian date when the sun crosses a given altitude (advanced/internal-leaning).

## Lunar

### `getMoonPosition(date, lat, lng)`

Returns `{ azimuth, altitude, distance, parallacticAngle }` (`distance` in kilometres; angles in radians).

### `getMoonTimes(date, lat, lng, inUTC?)`

Returns moonrise/moonset metadata (`time`, compass `azimuth` string, `direction`). Samples altitude across the day.

**Edges:** Events exactly at hour `0` must be handled with explicit `undefined` checks (not truthiness). Days with no rise or set need clear empty/`alwaysUp`/`alwaysDown` signalling — do not treat azimuth `0` as a real bearing when time is missing. Prefer `inUTC: true` when the host timezone must not affect the civil day window.

### `getMoonPhase(date)`

Returns `{ phase, percentage, age, nextNewMoon, nextFullMoon }` with phase labels such as `New Moon`, `Waxing Crescent`, … `Waning Crescent`.

**Edges:** Phase logic must not depend on a hard-coded product timezone; treat age modulo and “next event” fields carefully across epochs. Harden under roadmap item `moon-phase-timezone-hardening`.

## Coordinates and compass

- Julian helpers: `toJulian`, `fromJulian`, `toDays`
- `azimuthToDirection(degrees)` — nearest eight-point name
- `normalizeAzimuth(degrees)` — normalize toward `[0, 360)`
- `getCompassAzimuth(time, lat, lng, isSun)` — north-based degrees + direction for sun or moon at `time` (`null` time should not invent a fake north)

Constants from `constants.ts` (Julian offsets, `DEGREES_TO_RADIANS`, etc.) may be exported for advanced callers.

## Resources

- [Sunrise equation](https://en.wikipedia.org/wiki/Sunrise_equation)
- [Position of the Moon](https://en.wikipedia.org/wiki/Position_of_the_Moon)

## Related

- [Architecture](architecture.md)
- [Getting started](getting-started.md)
