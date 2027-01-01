# Sanity project structure

The Studio is standalone in `studio/`. The Next.js app in `frontend/` queries it.

```
studio/
├── sanity.config.ts           # Studio configuration (plugins, schema, structure)
├── sanity.cli.ts              # CLI configuration (project ID, dataset, TypeGen)
└── src/
    ├── features/structure/structure.ts   # Custom desk structure
    └── schemaTypes/
        ├── index.ts           # Exports all types
        ├── documents/         # Grouped by modules, navigation, pages, settings
        ├── fields/            # Shared field types
        └── objects/           # Embeddable/reusable types
frontend/
├── sanity.cli.ts              # Frontend TypeGen configuration
└── src/libs/sanity/
    ├── client.ts              # Client and sanityFetch()
    ├── assets/image.ts        # urlFor()
    ├── fragments/
    ├── queries/
    └── types/                 # Generated types
sanity.schema.json             # Extracted schema used by TypeGen
```

The `@features/*` alias in `studio/` maps to `src/features/*`.

The frontend URL must be in CORS origins in the Sanity project settings.

## File naming

- **camelCase** for schema files: `textModule.ts`, `socialProfile.ts`
- `.ts` for schemas/utilities, `.tsx` for React components
- Each schema exports a named const matching filename

## Deploying

From `studio/`, deploy the Studio and its schema to Sanity cloud:

```bash
pnpm run deploy
```

Keep the `run`: plain `pnpm deploy` is a pnpm built-in, not this script.
