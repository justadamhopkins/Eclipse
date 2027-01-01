# Frontend architecture

Next.js App Router, React, CSS Modules.

## Components

Components follow Atomic Design, in `frontend/src/components/`:

- `_atoms/` - primitive UI elements
- `_molecules/` - composed atoms
- `_organisms/` - complex UI sections
- `_templates/` - page-level layouts
- `core/` - foundational wrappers (e.g. `AppContainer`)

## Path aliases

Aliases are configured in both `tsconfig.json` and `vitest.config.ts`. Keep the two in sync.

- `@atoms/*` → `src/components/_atoms/*`
- `@molecules/*` → `src/components/_molecules/*`
- `@organisms/*` → `src/components/_organisms/*`
- `@templates/*` → `src/components/_templates/*`
- `@core/*` → `src/components/core/*`
- `@utilities/*` → `src/components/utilities/*`
- `@hooks/*` → `src/hooks/*`
- `@libs/*` → `src/libs/*`
- `@utils/*` → `src/utils/*`
- `@helpers/*` → `src/helpers/*`
- `@constants/*` → `src/constants/*`
- `@typings/*` → `src/types/*`
- `@styles/*` → `src/styles/*`
- `@tests/*` → `src/tests/*`

## Data fetching

- Server-side: `sanityFetch()` with ISR. See [Next.js and Sanity](../sanity/nextjs.md).
- Client-side: TanStack Query.

## Environment variables

Varlock validates env vars against `.env.schema`. Declare new variables there and read them through `ENV` from `varlock/env`.

- `NEXT_PUBLIC_SANITY_PROJECT_ID`
- `NEXT_PUBLIC_SANITY_DATASET`
- `NEXT_PUBLIC_SANITY_API_VERSION`
- `SANITY_READ_TOKEN`
