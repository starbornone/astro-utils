# Development

Local workflow for contributors and coding agents working on Astro Utils.

## Setup

```bash
npm install
npm run build
```

See [getting-started.md](getting-started.md) if install/`prepare` misbehaves.

## Scripts (`package.json`)

| Script | Purpose |
| --- | --- |
| `npm run build` | `rimraf dist && tsc` — produce `dist/` |
| `npm run watch` | `tsc -w` |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint` | ESLint on `src/**/*.ts` **with `--fix`** (mutates files) |
| `npm run lint:check` | ESLint without writing |
| `npm run format` / `format:check` | Prettier write / check |
| `npm test` | Jest (`ts-jest`); may pass with zero tests |
| `npm run test:watch` | Jest watch mode |
| `npm run test:coverage` | Jest with coverage |
| `npm run ci` | `typecheck` → `lint:check` → `format:check` → `test` |

Prefer `lint:check` in automation and review. Use `lint` only when you intend to apply ESLint fixes.

There is **no** GitHub Actions (or other CI) config in the repo today. `npm run ci` is the local equivalent of a merge gate.

## Layout agents should respect

```
src/           # library source — primary edit surface
docs/          # documentation (keep in sync with behaviour)
roadmap/       # todo / completed / cancelled JSON
dist/          # generated — do not hand-edit
```

- One small module per concern is the norm (`altitude.ts`, `toJulian.ts`, `getSunTimes.ts`, …).
- Shared numeric constants belong in `constants.ts` when reused.
- Public surface must be re-exported from `src/index.ts` when you add a consumer-facing API.
- Jest expects tests at `**/__tests__/**/*.test.ts` (`jest.config.js`). `tsconfig` excludes that folder from compilation.

## Testing expectations

- Add behavioural tests for astronomy results (known dates/locations), not only smoke imports.
- Cover edge cases called out in [api.md](api.md): polar latitudes, invalid dates, missing moonrise/moonset, timezone-sensitive APIs.
- Do not treat `--passWithNoTests` as permission to skip tests for behavioural changes.

## Formatting and types

- TypeScript `strict: true`
- Prettier: single quotes, trailing commas (`es5`) per `.prettierrc`
- ESLint: `@typescript-eslint/recommended`

## Safe change checklist

1. Prefer a small diff in the relevant `src/` file(s).
2. Update exports and [api.md](api.md) / README when the public contract changes.
3. Run `npm run ci` (or at least `typecheck` + `test`) before finishing.
4. Move roadmap items in the same change ([roadmap-format.md](roadmap-format.md)).

## Related

- [Contributing](contributing.md)
- [Architecture](architecture.md)
- [AGENTS.md](../AGENTS.md)
