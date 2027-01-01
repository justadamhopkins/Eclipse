# Sanity TypeGen

## Workflow

After any schema or query change, run from `frontend/`:

```bash
pnpm sanity:typegen
```

It extracts the Studio schema to the root `sanity.schema.json`, then generates `frontend/src/libs/sanity/types/sanity.types.ts`. Commit both generated files.

Configuration lives in `sanity.cli.ts`. `sanity-typegen.json` is deprecated.

Frontend TypeGen only scans `src/libs/sanity/`, so queries elsewhere get no types.

## Usage in code

`overloadClientMethods: true` makes `client.fetch()` return typed results for queries wrapped in `defineQuery`. Types can also be imported directly:

```typescript
import type { PAGE_QUERY_RESULT } from '@libs/sanity/types/sanity.types';
```

### Required fields

`--enforce-required-fields` is set on extraction, so `required()` validation becomes a non-optional type.

> **Warning:** If you use draft previews, fields may still be `undefined` even with required validation, since drafts can be in an invalid state.

### Type utilities

TypeGen provides utilities for working with complex types:

```typescript
import type { Get, FilterByType } from 'sanity';
import type { Page, PageBuilder } from './sanity.types';

// Extract deeply nested type (up to 20 levels)
type HeroSection = Get<Page, 'sections', number, 'hero'>;

// Filter specific types from unions using _type discriminator
type HeroBlock = FilterByType<PageBuilder, 'hero'>;
```

### Unique query names

All queries must have unique variable names. Duplicate names across files will cause TypeGen to silently overwrite types. Use descriptive, scoped names:

```typescript
// Unique names
const POSTS_INDEX_QUERY = defineQuery(`*[_type == "post"]{ title }`);
const POST_DETAIL_QUERY = defineQuery(
  `*[_type == "post" && slug.current == $slug][0]`,
);

// Duplicate names will conflict
const QUERY = defineQuery(`*[_type == "post"]`); // file-a.ts
const QUERY = defineQuery(`*[_type == "author"]`); // file-b.ts - overwrites!
```

### Supported query formats

Queries must be assigned to a variable using `groq` or `defineQuery`:

```typescript
// Works - groq template tag
const query = groq`*[_type == "post"]`;

// Works - defineQuery
const query = defineQuery(`*[_type == "post"]`);

// Won't work - inline query
await client.fetch(groq`*[_type == "post"]`);
```

### Supported file types

TypeGen parses queries from: `.ts`, `.tsx`, `.js`, `.jsx`, `.astro`, `.svelte`, `.vue`

### Skipping individual queries

Add `@sanity-typegen-ignore` in a comment before a query to skip type generation:

```typescript
// @sanity-typegen-ignore
const debugQuery = groq`*[_type == "debug"]`;
```
