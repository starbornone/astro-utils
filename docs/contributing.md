# Contributing

Thank you for improving Astro Utils. This project is a small calculation library — keep changes focused, typed, and documented.

## Propose changes

1. Open from a clear problem: wrong result, missing export, clearer docs, or a roadmap item in [roadmap/roadmap.json](../roadmap/roadmap.json).
2. Prefer the smallest fix that matches existing module style (pure functions, strict TypeScript).
3. Do not add product surfaces the README does not support (auth, databases, servers, UIs, extra celestial bodies) unless the roadmap is updated first with a deliberate new item.

## Quality bar

Before you consider work done:

- `npm run typecheck` passes
- `npm run lint:check` and `npm run format:check` are clean for touched files
- `npm test` covers new or fixed behaviour where practical
- README feature bullets and [api.md](api.md) still match reality
- Roadmap files reflect the work (see below)

## Documentation updates

Update docs when you change:

- Install/build/verify steps → [getting-started.md](getting-started.md), [development.md](development.md)
- Module boundaries or data flow → [architecture.md](architecture.md)
- Public functions, units, or edge behaviour → [api.md](api.md) and the [README](../README.md)
- Process or roadmap rules → [AGENTS.md](../AGENTS.md), [roadmap-format.md](roadmap-format.md)

Keep the README as the human entry point; link out rather than duplicating long guides.

## Roadmap moves with the work

Roadmap items live in three files under [`roadmap/`](../roadmap/). **Update them in the same change as the code or docs they describe.**

- Finishing work → move the item from `roadmap.json` to the end of `completed.json` and set `completedAt`
- Dropping work → move to `cancelled.json` with `cancelledAt` and a short `reason`
- Never rename or reuse an item `id`
- Never mark complete unless the work is actually done

Full contract: [roadmap-format.md](roadmap-format.md).

## Pull requests / reviews

Assumption: contributors use normal git branches and reviews. There is no project-specific PR template. Describe:

- What astronomy behaviour or packaging issue changed
- How you verified it (commands + any reference dates/locations)
- Which roadmap `id`s moved
